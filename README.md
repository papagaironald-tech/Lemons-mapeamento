-- Lemons-mapeamento v1.0 | mapeia o jogo e salva relatorios no workspace do executor
-- Universal: so API publica do Roblox + funcoes comuns de executor, sem offsets.
-- Textos sem acento de proposito: o Delta mostrou acentos quebrados na tela.
-- Arquivos gerados em <workspace>/Lemons-mapeamento/ (no Delta: Delta/Workspace/Lemons-mapeamento):
--   *_01_resumo.txt   ambiente, personagem, controles, remotes, scripts, pontos de interesse
--   *_02_arvore.txt   arvore de instancias (repeticoes resumidas)
--   *_03_codigo.txt   codigo decompilado dos scripts do cliente
--   *_04_funcoes.txt  exports de modulos, ambientes de scripts e funcoes em memoria
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local CollectionService = game:GetService("CollectionService")
local ContextActionService = game:GetService("ContextActionService")
local UserInputService = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")

local LocalPlayer = Players.LocalPlayer
local VERSION = "1.0"

-- executar de novo cancela e remove a instancia anterior
local env = (getgenv and getgenv()) or _G
if env.LemonsMapUnload then pcall(env.LemonsMapUnload) end

local Config = {
    FolderName = "Lemons-mapeamento",
    FrameBudgetMs = 8,         -- ms de trabalho por frame. Maior = mais rapido, menos liso
    MaxDepth = 14,
    RepeatLimit = 6,           -- nomes iguais acima disso viram 1 linha + 1 representante
    ClassCollapseLimit = 60,   -- filhos da mesma classe acima disso viram um resumo
    MaxLinesPerService = 8000,
    PartAttributes = false,    -- ler atributos de BaseParts (mais lento)
    PoiSamples = 40,           -- exemplos por categoria de ponto de interesse
    RedactPlayers = true,      -- troca nomes de jogadores por <LP>, <P2>... nos nomes de instancias

    MaxSummaryChars = 250000,
    MaxTreeChars = 600000,
    MaxCodeChars = 1200000,
    MaxFuncChars = 400000,

    Decompile = true,
    MaxDecompileScripts = 120,
    MaxScriptChars = 150000,
    DecompileTimeout = 6,      -- segundos por script (so vale se o decompile ceder o controle)
    Modules = true,
    GCScan = true,
    GCMaxFunctions = 6000,
    GCMaxPerSource = 60,
}

-- servicos varridos (ServerScriptService/ServerStorage aparecem vazios no cliente)
local SCAN = {
    "Workspace", "ReplicatedStorage", "ReplicatedFirst", "StarterGui", "StarterPack",
    "StarterPlayer", "Players", "Lighting", "SoundService", "Teams", "TextChatService",
    "ServerScriptService", "ServerStorage",
}

-- funcoes de executor (nil se nao existirem)
local API = {
    writefile = writefile,
    appendfile = appendfile,
    makefolder = makefolder,
    decompile = decompile,
    getloadedmodules = getloadedmodules,
    getconnections = getconnections,
    getnilinstances = getnilinstances,
    getgc = getgc,
    getsenv = getsenv,
    iscclosure = iscclosure,
    isexecutorclosure = isexecutorclosure or checkclosure or is_synapse_function,
    identifyexecutor = identifyexecutor,
    setclipboard = setclipboard,
    getinfo = (debug and debug.getinfo) or getinfo,
    getconstants = (debug and debug.getconstants) or getconstants,
}

local State = {
    cancel = false,
    done = false,
    phaseIndex = 0,
    totalPhases = 8,
    phase = "Preparando",
    detail = "",
    t0 = os.clock(),
    errors = {},
    files = {},
}
local CANCEL = {} -- sentinela de cancelamento

----------------------------------------------------------------------
-- Fatiamento de tempo: cede o controle quando o orcamento do frame acaba
----------------------------------------------------------------------
local sliceStart = os.clock()
local function tick()
    if State.cancel then error(CANCEL, 0) end
    if os.clock() - sliceStart >= Config.FrameBudgetMs / 1000 then
        RunService.Heartbeat:Wait()
        sliceStart = os.clock()
        if State.cancel then error(CANCEL, 0) end
    end
end

local function setPhase(name)
    State.phaseIndex += 1
    State.phase = name
    State.detail = ""
end
local function setDetail(s) State.detail = s end

----------------------------------------------------------------------
-- Utilitarios de texto
----------------------------------------------------------------------
local function clip(s, n)
    s = tostring(s)
    s = (string.gsub(s, "%c", " "))
    if #s > n then s = string.sub(s, 1, n - 3) .. "..." end
    return s
end

local PlayerNames = {}
local function buildPlayerNames()
    if not Config.RedactPlayers then return end
    local i = 1
    for _, p in ipairs(Players:GetPlayers()) do
        local alias = (p == LocalPlayer) and "<LP>" or ("<P" .. i .. ">")
        PlayerNames[p.Name] = alias
        PlayerNames[p.DisplayName] = alias
        i += 1
    end
end

local function cleanName(s)
    return clip(PlayerNames[s] or s, 60)
end

local function redactText(s)
    s = tostring(s)
    for real, alias in pairs(PlayerNames) do
        if real ~= "" and string.find(s, real, 1, true) then
            s = string.gsub(s, (string.gsub(real, "%p", "%%%0")), alias)
        end
    end
    return s
end

local function fmt(n)
    return tostring(math.floor(n * 10 + 0.5) / 10)
end
local function fmtV3(v)
    return fmt(v.X) .. "," .. fmt(v.Y) .. "," .. fmt(v.Z)
end

local function prop(inst, name)
    local ok, v = pcall(function() return inst[name] end)
    if not ok then return "?" end
    return tostring(v)
end

local function fnInfo(f)
    if type(f) ~= "function" then return nil end
    if API.getinfo then
        local ok, i = pcall(API.getinfo, f)
        if ok and type(i) == "table" then
            local src = tostring(i.short_src or i.source or "")
            src = (string.gsub(src, "^[=@]", ""))
            return { source = src, name = i.name, line = i.linedefined or i.currentline,
                params = i.numparams or i.nparams, nups = i.nups }
        end
    end
    if debug and debug.info then
        local ok, src, line, name, np = pcall(debug.info, f, "slna")
        if ok then
            return { source = tostring(src or ""), name = name, line = line, params = np }
        end
    end
    return nil
end

local function describeValue(v, depth)
    local t = typeof(v)
    if t == "function" then
        local i = fnInfo(v)
        if i then
            return string.format("fn(%s,p%s,%s:%s)", tostring(i.name or "?"), tostring(i.params or "?"),
                tostring(i.source or "?"), tostring(i.line or "?"))
        end
        return "fn"
    elseif t == "table" then
        if depth >= 2 then return "{...}" end
        local parts, n = {}, 0
        local ok = pcall(function()
            for k, val in pairs(v) do
                n += 1
                if n <= 40 then parts[#parts + 1] = tostring(k) .. "=" .. describeValue(val, depth + 1) end
            end
        end)
        if not ok then return "{erro ao ler}" end
        return "{" .. table.concat(parts, ", ") .. (n > 40 and (", ...+" .. (n - 40)) or "") .. "}"
    elseif t == "string" then
        return '"' .. clip(v, 40) .. '"'
    elseif t == "Instance" then
        return "Instance:" .. v.ClassName .. ":" .. cleanName(v.Name)
    end
    return tostring(v)
end

local CORE_PREFIXES = { "CoreGui", "CorePackages", "RobloxGui" }
local function isCorePath(p)
    for _, pre in ipairs(CORE_PREFIXES) do
        if string.find(p, pre, 1, true) == 1 then return true end
    end
    return false
end

local DEFAULT_SCRIPTS = { "PlayerModule", "RbxCharacterSounds", "ChatScript", "BubbleChat" }
local function isDefaultScript(path)
    for _, n in ipairs(DEFAULT_SCRIPTS) do
        if string.find(path, "." .. n, 1, true) or string.find(path, n .. ".", 1, true) then return true end
    end
    return false
end

----------------------------------------------------------------------
-- Escrita em arquivo com buffer (nao guarda o relatorio inteiro na memoria)
----------------------------------------------------------------------
local W = {}

local function newWriter(fileName, maxChars)
    local path = Config.FolderName .. "/" .. fileName
    local w = { path = path, buf = {}, bufSize = 0, total = 0, max = maxChars,
        truncated = false, created = false, all = "" }

    function w.flush()
        if #w.buf == 0 then return end
        local data = table.concat(w.buf)
        w.buf = {}
        w.bufSize = 0
        local ok, err
        if not w.created then
            ok, err = pcall(API.writefile, path, data)
            w.created = ok
            w.all = data
        elseif API.appendfile then
            ok, err = pcall(API.appendfile, path, data)
        else
            w.all = w.all .. data
            ok, err = pcall(API.writefile, path, w.all)
        end
        if not ok then
            State.errors[#State.errors + 1] = "escrita " .. path .. ": " .. tostring(err)
        end
    end

    function w.add(line)
        if w.truncated then return false end
        local n = #line + 1
        if w.total + n > w.max then
            w.truncated = true
            w.buf[#w.buf + 1] = "[TRUNCADO: limite de tamanho do arquivo atingido]\n"
            w.flush()
            return false
        end
        w.buf[#w.buf + 1] = line
        w.buf[#w.buf + 1] = "\n"
        w.bufSize += n
        w.total += n
        if w.bufSize >= 32768 then w.flush() end
        return true
    end

    return w
end

local function S(line) return W.sum.add(line) end
local function flushAll()
    for _, w in pairs(W) do w.flush() end
end

----------------------------------------------------------------------
-- Painel de progresso
----------------------------------------------------------------------
local function getContainer()
    local ok, ui = pcall(function() return gethui and gethui() end)
    if ok and ui then return ui end
    ok, ui = pcall(function() return CoreGui end)
    if ok and ui then return ui end
    return LocalPlayer:WaitForChild("PlayerGui")
end

local Gui = Instance.new("ScreenGui")
Gui.Name = "LemonsMap"
Gui.ResetOnSpawn = false
Gui.IgnoreGuiInset = true
Gui.Parent = getContainer()

local function corner(obj, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 6)
    c.Parent = obj
end

local Panel = Instance.new("Frame")
Panel.AnchorPoint = Vector2.new(0.5, 0)
Panel.Position = UDim2.new(0.5, 0, 0, 8)
Panel.Size = UDim2.fromOffset(300, 124)
Panel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Panel.Active = true
Panel.Parent = Gui
corner(Panel, 8)

local function label(y, h, size, color, bold)
    local l = Instance.new("TextLabel")
    l.Position = UDim2.fromOffset(8, y)
    l.Size = UDim2.fromOffset(284, h)
    l.BackgroundTransparency = 1
    l.TextColor3 = color
    l.Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham
    l.TextSize = size
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.TextYAlignment = Enum.TextYAlignment.Top
    l.TextWrapped = true
    l.Parent = Panel
    return l
end

local TitleLabel = label(4, 18, 13, Color3.new(1, 1, 1), true)
TitleLabel.Text = "Lemons-mapeamento v" .. VERSION
local PhaseLabel = label(24, 18, 13, Color3.fromRGB(90, 220, 120), true)
local DetailLabel = label(44, 32, 11, Color3.fromRGB(180, 180, 180), false)

local BarBg = Instance.new("Frame")
BarBg.Position = UDim2.fromOffset(8, 80)
BarBg.Size = UDim2.fromOffset(284, 8)
BarBg.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
BarBg.BorderSizePixel = 0
BarBg.Parent = Panel
corner(BarBg, 4)
local BarFill = Instance.new("Frame")
BarFill.Size = UDim2.fromScale(0, 1)
BarFill.BackgroundColor3 = Color3.fromRGB(46, 140, 80)
BarFill.BorderSizePixel = 0
BarFill.Parent = BarBg
corner(BarFill, 4)

local function makeButton(text, x, w, color)
    local b = Instance.new("TextButton")
    b.Position = UDim2.fromOffset(x, 94)
    b.Size = UDim2.fromOffset(w, 24)
    b.BackgroundColor3 = color
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 12
    b.Text = text
    b.Parent = Panel
    corner(b)
    return b
end
local CancelBtn = makeButton("Cancelar", 8, 138, Color3.fromRGB(130, 30, 30))
local CopyBtn = makeButton("Copiar caminhos", 154, 138, Color3.fromRGB(48, 48, 48))

local uiAcc = 0
local uiConn = RunService.Heartbeat:Connect(function(dt)
    uiAcc += dt
    if uiAcc < 0.2 then return end
    uiAcc = 0
    local elapsed = (State.endTime or os.clock()) - State.t0
    if State.done then
        PhaseLabel.Text = string.format("Concluido em %.1f s", elapsed)
        BarFill.Size = UDim2.fromScale(1, 1)
    else
        PhaseLabel.Text = string.format("[%d/%d] %s  %.1fs", State.phaseIndex, State.totalPhases, State.phase, elapsed)
        BarFill.Size = UDim2.fromScale(math.clamp((State.phaseIndex - 1) / State.totalPhases, 0, 1), 1)
    end
    DetailLabel.Text = State.detail
end)

local function unload()
    State.cancel = true
    if uiConn then uiConn:Disconnect() end
    Gui:Destroy()
    if env.LemonsMapUnload == unload then env.LemonsMapUnload = nil end
end
env.LemonsMapUnload = unload

CancelBtn.Activated:Connect(function()
    if State.done then unload() else State.cancel = true end
end)
CopyBtn.Activated:Connect(function()
    if API.setclipboard and #State.files > 0 then
        pcall(API.setclipboard, table.concat(State.files, "\n"))
        TitleLabel.Text = "Caminhos copiados"
    else
        TitleLabel.Text = "Nada para copiar ainda"
    end
end)

----------------------------------------------------------------------
-- Personagem controlado (mesma logica do script de pulo: segue a camera)
----------------------------------------------------------------------
local function getRig()
    local char, hum, root
    local cam = workspace.CurrentCamera
    local subject = cam and cam.CameraSubject
    if subject then
        if subject:IsA("Humanoid") then
            hum, char = subject, subject.Parent
        elseif subject:IsA("BasePart") then
            root = subject
            char = subject:FindFirstAncestorOfClass("Model")
        end
    end
    if not char then char = LocalPlayer.Character end
    if not char then return nil end
    hum = hum or char:FindFirstChildOfClass("Humanoid")
    root = root
        or char:FindFirstChild("HumanoidRootPart")
        or (char:IsA("Model") and char.PrimaryPart)
        or char:FindFirstChildWhichIsA("BasePart")
    return char, hum, root
end

----------------------------------------------------------------------
-- Arvore de instancias
----------------------------------------------------------------------
local function details(inst, cls)
    local t = {}
    if inst:IsA("BasePart") then
        t[#t + 1] = "pos=" .. fmtV3(inst.Position)
        t[#t + 1] = "size=" .. fmtV3(inst.Size)
        if inst.Anchored then t[#t + 1] = "anch" end
        if not inst.CanCollide then t[#t + 1] = "noCollide" end
        if inst.Transparency > 0 then t[#t + 1] = "tr=" .. fmt(inst.Transparency) end
    elseif cls == "Model" then
        local pp = inst.PrimaryPart
        if pp then t[#t + 1] = "primary=" .. cleanName(pp.Name) end
    elseif cls == "Humanoid" then
        t[#t + 1] = "ws=" .. prop(inst, "WalkSpeed")
        t[#t + 1] = "jp=" .. prop(inst, "JumpPower")
        t[#t + 1] = "jh=" .. prop(inst, "JumpHeight")
        t[#t + 1] = "useJP=" .. prop(inst, "UseJumpPower")
        t[#t + 1] = "hip=" .. prop(inst, "HipHeight")
        t[#t + 1] = "hp=" .. prop(inst, "Health") .. "/" .. prop(inst, "MaxHealth")
    elseif inst:IsA("LuaSourceContainer") then
        if cls ~= "ModuleScript" then t[#t + 1] = "enabled=" .. prop(inst, "Enabled") end
        if cls == "Script" then t[#t + 1] = "runctx=" .. prop(inst, "RunContext") end
    elseif inst:IsA("ValueBase") then
        local v = inst.Value
        t[#t + 1] = "value=" .. (typeof(v) == "Instance" and redactText(v:GetFullName()) or clip(v, 40))
    elseif inst:IsA("GuiObject") then
        if not inst.Visible then t[#t + 1] = "hidden" end
        if inst:IsA("TextLabel") or inst:IsA("TextButton") or inst:IsA("TextBox") then
            local tx = inst.Text
            if tx ~= "" then t[#t + 1] = 'text="' .. redactText(clip(tx, 40)) .. '"' end
        elseif inst:IsA("ImageLabel") or inst:IsA("ImageButton") then
            if inst.Image ~= "" then t[#t + 1] = "img=" .. clip(inst.Image, 40) end
        end
        if inst:IsA("GuiButton") then t[#t + 1] = "button" end
    elseif cls == "ProximityPrompt" then
        t[#t + 1] = 'action="' .. clip(inst.ActionText, 30) .. '"'
        t[#t + 1] = 'object="' .. clip(inst.ObjectText, 30) .. '"'
    end

    if not inst:IsA("BasePart") or Config.PartAttributes then
        local attrs = inst:GetAttributes()
        local n = 0
        for k, v in pairs(attrs) do
            n += 1
            if n <= 6 then t[#t + 1] = "@" .. clip(k, 24) .. "=" .. clip(v, 24) end
        end
        if n > 6 then t[#t + 1] = "@+" .. (n - 6) end
    end
    local tags = CollectionService:GetTags(inst)
    if #tags > 0 then t[#t + 1] = "tags=" .. clip(table.concat(tags, ","), 60) end

    return table.concat(t, " ")
end

local function emit(inst, depth, ctx)
    local cls = inst.ClassName
    local ok, extra = pcall(details, inst, cls)
    if not ok then extra = "(erro ao ler)" end
    local text = string.rep("  ", depth) .. cls .. " " .. cleanName(inst.Name)
    if extra ~= "" then text = text .. " | " .. extra end
    ctx.w.add(text)
    ctx.lines += 1
end

local function emitLine(ctx, depth, text)
    ctx.w.add(string.rep("  ", depth) .. text)
    ctx.lines += 1
end

local function walk(inst, depth, ctx)
    tick()
    if ctx.lines >= ctx.maxLines then
        if not ctx.capNoted then
            ctx.capNoted = true
            ctx.w.add("[limite de linhas deste servico atingido]")
        end
        return
    end
    emit(inst, depth, ctx)

    local ok, children = pcall(inst.GetChildren, inst)
    if not ok or #children == 0 then return end
    if depth >= ctx.maxDepth then
        emitLine(ctx, depth + 1, "[profundidade maxima: " .. #children .. " filhos omitidos]")
        return
    end
    if not ctx.collapse then
        for i = 1, #children do walk(children[i], depth + 1, ctx) end
        return
    end

    -- agrupa por classe e, dentro da classe, por nome
    local byClass, order = {}, {}
    for i = 1, #children do
        local c = children[i]
        local cls = c.ClassName
        local g = byClass[cls]
        if not g then
            g = {}
            byClass[cls] = g
            order[#order + 1] = cls
        end
        g[#g + 1] = c
        if i % 512 == 0 then tick() end
    end

    for _, cls in ipairs(order) do
        local g = byClass[cls]
        if #g > Config.ClassCollapseLimit then
            local names = {}
            for i = 1, math.min(#g, 40) do names[#names + 1] = cleanName(g[i].Name) end
            emitLine(ctx, depth + 1, "[x" .. #g .. "] " .. cls .. " (resumo) nomes: "
                .. table.concat(names, ", ") .. (#g > 40 and ", ..." or ""))
            walk(g[1], depth + 2, ctx) -- representante
        else
            local byName, nameOrder = {}, {}
            for i = 1, #g do
                local nm = g[i].Name
                local ng = byName[nm]
                if not ng then
                    ng = {}
                    byName[nm] = ng
                    nameOrder[#nameOrder + 1] = nm
                end
                ng[#ng + 1] = g[i]
            end
            for _, nm in ipairs(nameOrder) do
                local ng = byName[nm]
                if #ng > Config.RepeatLimit then
                    emitLine(ctx, depth + 1, "[x" .. #ng .. "] " .. cls .. " " .. cleanName(nm)
                        .. " (iguais; 1 representante abaixo)")
                    walk(ng[1], depth + 2, ctx)
                else
                    for i = 1, #ng do walk(ng[i], depth + 1, ctx) end
                end
            end
        end
    end
end

----------------------------------------------------------------------
-- Coleta global (uma passada por todos os descendentes)
----------------------------------------------------------------------
local SCRIPT_CLASSES = { LocalScript = true, Script = true, ModuleScript = true }
local REMOTE_CLASSES = {
    RemoteEvent = true, RemoteFunction = true, UnreliableRemoteEvent = true,
    BindableEvent = true, BindableFunction = true,
}
local VALUE_CLASSES = {
    BoolValue = true, IntValue = true, NumberValue = true, StringValue = true, ObjectValue = true,
    CFrameValue = true, Vector3Value = true, Color3Value = true, BrickColorValue = true,
}
local POI_CLASSES = {
    SpawnLocation = "SpawnLocation", Seat = "Seat", VehicleSeat = "VehicleSeat",
    ProximityPrompt = "ProximityPrompt", ClickDetector = "ClickDetector",
    TouchTransmitter = "TouchInterest (parte que reage a toque)", Tool = "Tool", Humanoid = "Humanoid",
    BodyVelocity = "Forcas fisicas", BodyForce = "Forcas fisicas", BodyThrust = "Forcas fisicas",
    BodyPosition = "Forcas fisicas", BodyGyro = "Forcas fisicas", BodyAngularVelocity = "Forcas fisicas",
    RocketPropulsion = "Forcas fisicas", LinearVelocity = "Forcas fisicas", VectorForce = "Forcas fisicas",
    AlignPosition = "Forcas fisicas",
}

local Collected = {
    classCounts = {}, perService = {}, scripts = {}, remotes = {}, poi = {}, services = {},
    sortedScripts = {},
}

local function addPoi(cat, inst)
    local e = Collected.poi[cat]
    if not e then
        e = { count = 0, samples = {} }
        Collected.poi[cat] = e
    end
    e.count += 1
    if #e.samples < Config.PoiSamples then e.samples[#e.samples + 1] = inst end
end

local function poiExtra(cat, inst)
    local cls = inst.ClassName
    if cls == "SpawnLocation" then
        return "pos=" .. fmtV3(inst.Position) .. " enabled=" .. prop(inst, "Enabled") .. " neutral=" .. prop(inst, "Neutral")
    elseif cls == "ProximityPrompt" then
        return 'action="' .. clip(inst.ActionText, 30) .. '" hold=' .. prop(inst, "HoldDuration")
    elseif cls == "ClickDetector" then
        return "dist=" .. prop(inst, "MaxActivationDistance")
    elseif cls == "TouchTransmitter" then
        local p = inst.Parent
        if p and p:IsA("BasePart") then
            return "parte=" .. p.ClassName .. " pos=" .. fmtV3(p.Position) .. " canCollide=" .. tostring(p.CanCollide)
                .. " tr=" .. fmt(p.Transparency)
        end
    elseif inst:IsA("ValueBase") then
        local v = inst.Value
        return "value=" .. (typeof(v) == "Instance" and redactText(v:GetFullName()) or clip(v, 40))
    end
    return ""
end

local function resolveServices()
    for _, n in ipairs(SCAN) do
        local ok, svc = pcall(game.GetService, game, n)
        if ok and svc then Collected.services[#Collected.services + 1] = svc end
    end
end

local function phaseScan()
    local cc = Collected.classCounts
    for _, svc in ipairs(Collected.services) do
        setDetail("lendo " .. svc.Name)
        local ok, list = pcall(svc.GetDescendants, svc)
        if ok then
            local n = #list
            Collected.perService[svc.Name] = n
            for i = 1, n do
                local d = list[i]
                local cls = d.ClassName
                cc[cls] = (cc[cls] or 0) + 1
                local cat = POI_CLASSES[cls]
                if cat then
                    addPoi(cat, d)
                elseif SCRIPT_CLASSES[cls] then
                    if #Collected.scripts < 5000 then Collected.scripts[#Collected.scripts + 1] = d end
                elseif REMOTE_CLASSES[cls] then
                    if #Collected.remotes < 2000 then Collected.remotes[#Collected.remotes + 1] = d end
                elseif VALUE_CLASSES[cls] then
                    addPoi("Valores (ValueBase)", d)
                end
                if i % 256 == 0 then tick() end
            end
        else
            Collected.perService[svc.Name] = -1
        end
    end

    -- escreve a parte de estatisticas no resumo
    S("== INSTANCIAS POR SERVICO ==")
    for _, svc in ipairs(Collected.services) do
        local n = Collected.perService[svc.Name]
        S("  " .. svc.Name .. ": " .. (n and n >= 0 and tostring(n) or "inacessivel"))
    end
    S("(ServerScriptService e ServerStorage ficam vazios no cliente: o servidor nao replica o conteudo deles)")
    S("")

    local rows = {}
    for cls, n in pairs(cc) do rows[#rows + 1] = { cls = cls, n = n } end
    table.sort(rows, function(a, b) return a.n > b.n end)
    S("== CLASSES MAIS COMUNS (todos os servicos varridos) ==")
    for i = 1, math.min(#rows, 40) do S(string.format("  %6d  %s", rows[i].n, rows[i].cls)) end
    S("")

    S("== PONTOS DE INTERESSE ==")
    local cats = {}
    for cat in pairs(Collected.poi) do cats[#cats + 1] = cat end
    table.sort(cats)
    for _, cat in ipairs(cats) do
        local e = Collected.poi[cat]
        S("-- " .. cat .. ": " .. e.count .. " (mostrando " .. #e.samples .. ")")
        for _, inst in ipairs(e.samples) do
            local okp, path = pcall(inst.GetFullName, inst)
            local oke, extra = pcall(poiExtra, cat, inst)
            S("  " .. redactText(okp and path or "?") .. ((oke and extra ~= "") and (" | " .. extra) or ""))
        end
        tick()
    end
    S("")

    -- tags
    local okT, tags = pcall(CollectionService.GetAllTags, CollectionService)
    if okT and type(tags) == "table" and #tags > 0 then
        S("== TAGS (CollectionService) ==")
        for i, tag in ipairs(tags) do
            if i > 80 then
                S("  ... +" .. (#tags - 80) .. " tags")
                break
            end
            local okG, tagged = pcall(CollectionService.GetTagged, CollectionService, tag)
            local sample = ""
            if okG and tagged[1] then sample = redactText(tagged[1]:GetFullName()) end
            S("  " .. clip(tag, 40) .. ": " .. (okG and #tagged or -1) .. " (ex: " .. sample .. ")")
            tick()
        end
        S("")
    end

    -- instancias sem parent (scripts e remotes)
    if API.getnilinstances then
        local okN, nils = pcall(API.getnilinstances)
        if okN and type(nils) == "table" then
            S("== INSTANCIAS SEM PARENT (nil): " .. #nils .. " no total; scripts e remotes abaixo ==")
            local shown = 0
            for i = 1, #nils do
                local inst = nils[i]
                local cls = inst.ClassName
                if SCRIPT_CLASSES[cls] or REMOTE_CLASSES[cls] then
                    if shown < 100 then
                        S("  [" .. cls .. "] " .. cleanName(inst.Name))
                        shown += 1
                    end
                    if SCRIPT_CLASSES[cls] and #Collected.scripts < 5000 then
                        Collected.scripts[#Collected.scripts + 1] = inst
                    elseif REMOTE_CLASSES[cls] and #Collected.remotes < 2000 then
                        Collected.remotes[#Collected.remotes + 1] = inst
                    end
                end
                if i % 256 == 0 then tick() end
            end
            S("")
        end
    end
end

----------------------------------------------------------------------
-- Ambiente, personagem e controles
----------------------------------------------------------------------
local function phaseCharacter()
    S("== AMBIENTE ==")
    S("Gravity=" .. prop(workspace, "Gravity") .. " FallenPartsDestroyHeight=" .. prop(workspace, "FallenPartsDestroyHeight")
        .. " StreamingEnabled=" .. prop(workspace, "StreamingEnabled"))
    S("Jogadores no servidor: " .. #Players:GetPlayers() .. " | MaxPlayers=" .. prop(Players, "MaxPlayers"))
    local sp = game:GetService("StarterPlayer")
    S("StarterPlayer: WalkSpeed=" .. prop(sp, "CharacterWalkSpeed") .. " JumpPower=" .. prop(sp, "CharacterJumpPower")
        .. " JumpHeight=" .. prop(sp, "CharacterJumpHeight") .. " UseJumpPower=" .. prop(sp, "CharacterUseJumpPower")
        .. " AutoJump=" .. prop(sp, "AutoJumpEnabled") .. " CameraMode=" .. prop(sp, "CameraMode"))
    S("Entrada: Touch=" .. prop(UserInputService, "TouchEnabled") .. " Teclado=" .. prop(UserInputService, "KeyboardEnabled")
        .. " Gamepad=" .. prop(UserInputService, "GamepadEnabled"))
    local cam = workspace.CurrentCamera
    if cam then
        local subj = cam.CameraSubject
        S("Camera: tipo=" .. prop(cam, "CameraType") .. " FOV=" .. prop(cam, "FieldOfView") .. " subject="
            .. (subj and (subj.ClassName .. ":" .. cleanName(subj.Name)) or "nil"))
    end
    S("")

    S("== PERSONAGEM CONTROLADO (segue o CameraSubject) ==")
    local char, hum, root = getRig()
    if not char then
        S("Sem personagem agora (rode o script com o personagem na tela).")
    else
        S("Modelo: " .. redactText(char:GetFullName()) .. " | e o LocalPlayer.Character: " .. tostring(char == LocalPlayer.Character))
        if root then
            local v = root.AssemblyLinearVelocity
            S("Raiz: " .. root.ClassName .. " " .. cleanName(root.Name) .. " size=" .. fmtV3(root.Size)
                .. " anchored=" .. tostring(root.Anchored) .. " mass=" .. prop(root, "AssemblyMass")
                .. " vel=" .. fmtV3(v) .. " canCollide=" .. tostring(root.CanCollide))
        else
            S("Raiz: nao encontrada")
        end
        if hum then
            S("Humanoid: ws=" .. prop(hum, "WalkSpeed") .. " jp=" .. prop(hum, "JumpPower") .. " jh=" .. prop(hum, "JumpHeight")
                .. " useJP=" .. prop(hum, "UseJumpPower") .. " hip=" .. prop(hum, "HipHeight")
                .. " hp=" .. prop(hum, "Health") .. "/" .. prop(hum, "MaxHealth")
                .. " autoRotate=" .. prop(hum, "AutoRotate") .. " platformStand=" .. prop(hum, "PlatformStand")
                .. " sit=" .. prop(hum, "Sit") .. " rig=" .. prop(hum, "RigType"))
            S("Estado atual: " .. tostring(hum:GetState()))
            local off = {}
            for _, item in ipairs(Enum.HumanoidStateType:GetEnumItems()) do
                if item.Name ~= "None" then
                    local ok, enabled = pcall(hum.GetStateEnabled, hum, item)
                    if ok and enabled == false then off[#off + 1] = item.Name end
                end
            end
            S("Estados DESABILITADOS: " .. (#off > 0 and table.concat(off, ", ") or "nenhum"))
        else
            S("Humanoid: NAO existe (personagem customizado)")
        end

        -- forcas e movedores dentro do modelo
        local forces = {}
        for _, d in ipairs(char:GetDescendants()) do
            if POI_CLASSES[d.ClassName] == "Forcas fisicas" then
                forces[#forces + 1] = d.ClassName .. ":" .. cleanName(d.Name) .. " em " .. cleanName(d.Parent and d.Parent.Name or "?")
            end
        end
        S("Forcas/movedores no modelo: " .. (#forces > 0 and table.concat(forces, "; ") or "nenhum"))
        S("Subarvore do modelo controlado:")
        walk(char, 1, { w = W.sum, maxDepth = 5, lines = 0, maxLines = 200, collapse = false })
    end
    S("")

    S("== CONTROLES (ContextActionService) ==")
    local okC, bound = pcall(ContextActionService.GetAllBoundActionInfo, ContextActionService)
    if okC and type(bound) == "table" then
        local n = 0
        for name, info in pairs(bound) do
            n += 1
            S("  " .. clip(name, 40) .. " -> " .. describeValue(info, 0))
        end
        if n == 0 then S("  (nenhuma acao registrada)") end
    else
        S("  indisponivel")
    end
    S("")
end

----------------------------------------------------------------------
-- Remotes e handlers
----------------------------------------------------------------------
local function handlersOf(signal)
    if not API.getconnections then return nil, "getconnections indisponivel" end
    local ok, conns = pcall(API.getconnections, signal)
    if not ok or type(conns) ~= "table" then return nil, "falhou" end
    local out = {}
    for i = 1, math.min(#conns, 4) do
        local f
        pcall(function() f = conns[i].Function end)
        local info = fnInfo(f)
        out[#out + 1] = info and string.format("%s @ %s:%s", tostring(info.name or "?"),
            tostring(info.source), tostring(info.line or "?")) or "(sem info)"
    end
    return out, #conns
end

local function phaseRemotes()
    S("== REMOTES E BINDABLES (" .. #Collected.remotes .. ") ==")
    for i, r in ipairs(Collected.remotes) do
        if i > 500 then
            S("  ... +" .. (#Collected.remotes - 500) .. " omitidos")
            break
        end
        local okp, path = pcall(r.GetFullName, r)
        S("  [" .. r.ClassName .. "] " .. redactText(okp and path or cleanName(r.Name)))
        local cls = r.ClassName
        if cls == "RemoteEvent" or cls == "UnreliableRemoteEvent" then
            local hs, total = handlersOf(r.OnClientEvent)
            if hs then
                S("      handlers no cliente: " .. total .. (#hs > 0 and (" -> " .. table.concat(hs, " | ")) or ""))
            else
                S("      handlers: " .. tostring(total))
            end
        end
        if i % 8 == 0 then tick() end
    end
    S("")
end

----------------------------------------------------------------------
-- Inventario de scripts
----------------------------------------------------------------------
local function phaseScripts()
    local items = {}
    for i, s in ipairs(Collected.scripts) do
        local okp, path = pcall(s.GetFullName, s)
        path = okp and path or ("<nil>." .. s.Name)
        local cls = s.ClassName
        local prio = 50
        if string.find(path, "PlayerScripts", 1, true) then
            prio = 10
        elseif LocalPlayer.Character and s:IsDescendantOf(LocalPlayer.Character) then
            prio = 11
        elseif string.find(path, "PlayerGui", 1, true) then
            prio = 12
        elseif string.find(path, "StarterPlayer", 1, true) or string.find(path, "StarterGui", 1, true)
            or string.find(path, "ReplicatedFirst", 1, true) then
            prio = 15
        elseif string.find(path, "ReplicatedStorage", 1, true) then
            prio = 20
        end
        if cls == "ModuleScript" then prio += 1 end
        if cls == "Script" then prio += 30 end
        items[#items + 1] = { inst = s, path = path, cls = cls, prio = prio, default = isDefaultScript(path) }
        if i % 256 == 0 then tick() end
    end
    table.sort(items, function(a, b)
        if a.prio ~= b.prio then return a.prio < b.prio end
        return a.path < b.path
    end)
    Collected.sortedScripts = items

    S("== INVENTARIO DE SCRIPTS (" .. #items .. ") ==")
    S("(prioridade menor = mais provavel de controlar o personagem/UI no cliente; Script de servidor nao tem codigo visivel)")
    for i, it in ipairs(items) do
        if i > 800 then
            S("  ... +" .. (#items - 800) .. " omitidos")
            break
        end
        local extra = ""
        if it.cls ~= "ModuleScript" then extra = " enabled=" .. prop(it.inst, "Enabled") end
        if it.cls == "Script" then extra = extra .. " runctx=" .. prop(it.inst, "RunContext") end
        S(string.format("  p%02d [%s] %s%s%s", it.prio, it.cls, redactText(it.path), extra,
            it.default and " (padrao do Roblox)" or ""))
        if i % 64 == 0 then tick() end
    end
    S("")
end

----------------------------------------------------------------------
-- Arvore
----------------------------------------------------------------------
local function phaseTree()
    local t = W.tree
    t.add("== ARVORE DE INSTANCIAS ==")
    t.add("Formato: Classe Nome | detalhes. [xN] = N irmaos parecidos resumidos com 1 representante.")
    t.add("")
    for _, svc in ipairs(Collected.services) do
        if t.truncated then break end
        setDetail("arvore: " .. svc.Name)
        t.add("== " .. svc.Name .. " ==")
        walk(svc, 0, { w = t, maxDepth = Config.MaxDepth, lines = 0, maxLines = Config.MaxLinesPerService, collapse = true })
        t.add("")
        t.flush()
    end
end

----------------------------------------------------------------------
-- Codigo decompilado
----------------------------------------------------------------------
local function runsOnClient(inst)
    local ok, v = pcall(function() return inst.RunContext end)
    return ok and v == Enum.RunContext.Client
end

local function decompileWithTimeout(inst)
    local done, result, err = false, nil, nil
    task.spawn(function()
        local ok, r = pcall(API.decompile, inst)
        if ok then result = r else err = tostring(r) end
        done = true
    end)
    local t0 = os.clock()
    while not done and os.clock() - t0 < Config.DecompileTimeout do
        RunService.Heartbeat:Wait()
        if State.cancel then error(CANCEL, 0) end
    end
    if not done then return nil, "timeout" end
    if result == nil then return nil, err or "sem resultado" end
    return tostring(result), nil
end

-- require de modulo ja carregado; se o modulo travar, desiste depois de 2 s
local function requireWithTimeout(m)
    local done, ok, ret = false, false, nil
    task.spawn(function()
        ok, ret = pcall(require, m)
        done = true
    end)
    local t0 = os.clock()
    while not done and os.clock() - t0 < 2 do
        RunService.Heartbeat:Wait()
        if State.cancel then error(CANCEL, 0) end
    end
    if not done then return false, "timeout" end
    return ok, ret
end

local function phaseCode()
    local c = W.code
    c.add("== CODIGO DOS SCRIPTS (decompilado) ==")
    if not Config.Decompile or not API.decompile then
        c.add("decompile indisponivel ou desligado neste executor. Use 04_funcoes.txt.")
        S("Codigo: decompile indisponivel.")
        return
    end
    local done, failed, consecFail = 0, 0, 0
    for _, it in ipairs(Collected.sortedScripts) do
        if done >= Config.MaxDecompileScripts or c.truncated or consecFail >= 8 then break end
        local want = not it.default and (it.cls ~= "Script" or runsOnClient(it.inst))
        if want then
            setDetail(string.format("decompilando %d: %s", done + 1, clip(it.path, 50)))
            local src, err = decompileWithTimeout(it.inst)
            if src and #src > 0 then
                if #src > Config.MaxScriptChars then
                    src = string.sub(src, 1, Config.MaxScriptChars) .. "\n-- [TRUNCADO]"
                end
                c.add("### " .. redactText(it.path) .. " [" .. it.cls .. "] " .. #src .. " chars")
                c.add(src)
                c.add("")
                done += 1
                consecFail = 0
            else
                failed += 1
                consecFail += 1
                c.add("### " .. redactText(it.path) .. " [" .. it.cls .. "] FALHOU: " .. tostring(err))
            end
            c.flush()
            tick()
        end
    end
    if consecFail >= 8 then c.add("[decompile interrompido: 8 falhas seguidas]") end
    S("Codigo decompilado: " .. done .. " scripts, " .. failed .. " falhas (ver 03_codigo.txt).")
end

----------------------------------------------------------------------
-- Modulos carregados e ambientes de scripts
----------------------------------------------------------------------
local function phaseModules()
    local f = W.func
    f.add("== MODULOS CARREGADOS (valor retornado por require, ja carregados) ==")
    if not Config.Modules or not API.getloadedmodules then
        f.add("getloadedmodules indisponivel ou desligado.")
    else
        local ok, mods = pcall(API.getloadedmodules)
        if ok and type(mods) == "table" then
            f.add("Total de modulos carregados: " .. #mods)
            local shown = 0
            for _, m in ipairs(mods) do
                if shown >= 250 or f.truncated then break end
                local okp, path = pcall(m.GetFullName, m)
                path = okp and path or "?"
                if not isCorePath(path) and not isDefaultScript(path) then
                    setDetail("modulo: " .. clip(path, 50))
                    local okr, ret = requireWithTimeout(m)
                    f.add("### " .. redactText(path))
                    f.add("  " .. (okr and describeValue(ret, 0) or ("require falhou: " .. tostring(ret))))
                    shown += 1
                end
                tick()
            end
        else
            f.add("getloadedmodules falhou.")
        end
    end
    f.add("")

    f.add("== AMBIENTES DE LOCALSCRIPTS (getsenv: variaveis e funcoes globais do script) ==")
    if not API.getsenv then
        f.add("getsenv indisponivel.")
    else
        local shown = 0
        for _, it in ipairs(Collected.sortedScripts) do
            if shown >= 60 or f.truncated then break end
            if it.cls == "LocalScript" and not it.default then
                local ok, e = pcall(API.getsenv, it.inst)
                if ok and type(e) == "table" then
                    f.add("### " .. redactText(it.path))
                    local parts, n = {}, 0
                    pcall(function()
                        for k, v in pairs(e) do
                            n += 1
                            if n <= 50 then parts[#parts + 1] = tostring(k) .. "=" .. describeValue(v, 1) end
                        end
                    end)
                    f.add("  " .. table.concat(parts, ", ") .. (n > 50 and (", ...+" .. (n - 50)) or ""))
                    shown += 1
                end
                tick()
            end
        end
    end
    f.add("")
    f.flush()
end

----------------------------------------------------------------------
-- Funcoes em memoria (GC), agrupadas pelo script de origem
----------------------------------------------------------------------
local function phaseGC()
    local f = W.func
    f.add("== FUNCOES EM MEMORIA (getgc), agrupadas por script de origem ==")
    if not Config.GCScan or not API.getgc then
        f.add("getgc indisponivel ou desligado.")
        return
    end
    setDetail("lendo a memoria (getgc)... pode pausar 1 s")
    tick()
    local ok, list = pcall(API.getgc, false)
    if not ok or type(list) ~= "table" then
        f.add("getgc falhou: " .. tostring(list))
        return
    end

    local bySrc, srcOrder, total = {}, {}, 0
    for i = 1, #list do
        local fn = list[i]
        if type(fn) == "function" and total < Config.GCMaxFunctions then
            local isC = API.iscclosure and API.iscclosure(fn)
            local isExec = API.isexecutorclosure and API.isexecutorclosure(fn)
            if not isC and not isExec then
                local info = fnInfo(fn)
                if info and info.source ~= "" and not isCorePath(info.source) then
                    local g = bySrc[info.source]
                    if not g then
                        g = { n = 0, entries = {} }
                        bySrc[info.source] = g
                        srcOrder[#srcOrder + 1] = info.source
                    end
                    g.n += 1
                    total += 1
                    if #g.entries < Config.GCMaxPerSource then
                        local consts = {}
                        if API.getconstants then
                            local okc, cs = pcall(API.getconstants, fn)
                            if okc and type(cs) == "table" then
                                for _, cv in pairs(cs) do
                                    if type(cv) == "string" and #cv >= 2 and #cv <= 40 and #consts < 10 then
                                        consts[#consts + 1] = '"' .. clip(cv, 40) .. '"'
                                    end
                                end
                            end
                        end
                        g.entries[#g.entries + 1] = string.format("  %s L%s p%s u%s%s",
                            tostring(info.name or "?"), tostring(info.line or "?"),
                            tostring(info.params or "?"), tostring(info.nups or "?"),
                            #consts > 0 and (" consts: " .. table.concat(consts, ",")) or "")
                    end
                end
            end
        end
        if i % 64 == 0 then
            setDetail("funcoes: " .. i .. "/" .. #list .. " (" .. total .. " do jogo)")
            tick()
        end
    end

    table.sort(srcOrder)
    f.add("Funcoes do jogo encontradas: " .. total .. " em " .. #srcOrder .. " scripts (de " .. #list .. " objetos no GC)")
    for _, src in ipairs(srcOrder) do
        if f.truncated then break end
        local g = bySrc[src]
        f.add("### " .. redactText(src) .. " (" .. g.n .. " funcoes" .. (#g.entries < g.n and (", mostrando " .. #g.entries) or "") .. ")")
        for _, e in ipairs(g.entries) do f.add(redactText(e)) end
    end
    f.add("")
    S("Funcoes em memoria: " .. total .. " em " .. #srcOrder .. " scripts (ver 04_funcoes.txt).")
end

----------------------------------------------------------------------
-- Fluxo principal
----------------------------------------------------------------------
local function runPhase(name, fn)
    setPhase(name)
    local ok, err = pcall(fn)
    if not ok then
        if err == CANCEL then error(CANCEL, 0) end
        State.errors[#State.errors + 1] = name .. ": " .. tostring(err)
        S("[ERRO na fase '" .. name .. "': " .. tostring(err) .. "]")
    end
    flushAll()
end

local function initPhase()
    if not API.writefile then
        error("writefile indisponivel: este executor nao consegue salvar arquivos", 0)
    end
    if API.makefolder then pcall(API.makefolder, Config.FolderName) end
    buildPlayerNames()

    local gameName = tostring(game.Name)
    local done = false
    task.spawn(function()
        local ok, info = pcall(MarketplaceService.GetProductInfo, MarketplaceService, game.PlaceId)
        if ok and type(info) == "table" and info.Name then gameName = tostring(info.Name) end
        done = true
    end)
    local t0 = os.clock()
    while not done and os.clock() - t0 < 3 do RunService.Heartbeat:Wait() end

    local slug = (string.gsub(gameName, "[^%w]", "_"))
    slug = (string.gsub(slug, "_+", "_"))
    slug = (string.gsub(slug, "^_", ""))
    slug = string.sub(slug, 1, 24)
    if slug == "" then slug = "jogo" end
    local base = slug .. "_" .. tostring(game.PlaceId) .. "_" .. os.date("%Y%m%d_%H%M%S")

    W.sum = newWriter(base .. "_01_resumo.txt", Config.MaxSummaryChars)
    W.tree = newWriter(base .. "_02_arvore.txt", Config.MaxTreeChars)
    W.code = newWriter(base .. "_03_codigo.txt", Config.MaxCodeChars)
    W.func = newWriter(base .. "_04_funcoes.txt", Config.MaxFuncChars)
    for _, w in pairs({ W.sum, W.tree, W.code, W.func }) do
        State.files[#State.files + 1] = "Delta/Workspace/" .. w.path
    end
    table.sort(State.files)

    local execName = "desconhecido"
    if API.identifyexecutor then
        local ok, a, b = pcall(API.identifyexecutor)
        if ok then execName = tostring(a) .. (b and (" " .. tostring(b)) or "") end
    end
    S("== LEMONS-MAPEAMENTO v" .. VERSION .. " ==")
    S("Data: " .. os.date("%Y-%m-%d %H:%M:%S"))
    S("Jogo: " .. gameName .. " | PlaceId=" .. tostring(game.PlaceId) .. " | GameId=" .. tostring(game.GameId))
    S("Executor: " .. execName)
    local caps = {}
    for _, n in ipairs({ "decompile", "getloadedmodules", "getconnections", "getnilinstances", "getgc",
        "getsenv", "getinfo", "getconstants", "appendfile", "setclipboard" }) do
        caps[#caps + 1] = n .. "=" .. (API[n] and "sim" or "nao")
    end
    S("Funcoes do executor: " .. table.concat(caps, " "))
    S("Nomes de jogadores trocados por <LP>/<P2>...: " .. tostring(Config.RedactPlayers))
    S("")

    resolveServices()
end

local function finish(cancelled)
    flushAll()
    State.endTime = os.clock()
    local elapsed = State.endTime - State.t0
    if W.sum then
        S("== FIM ==")
        S(string.format("Tempo: %.1f s | %s", elapsed, cancelled and "CANCELADO" or "concluido"))
        for _, name in ipairs({ "sum", "tree", "code", "func" }) do
            local w = W[name]
            S(string.format("  %s: %d chars%s", w.path, w.total, w.truncated and " (TRUNCADO)" or ""))
        end
        if #State.errors > 0 then
            S("Erros:")
            for i, e in ipairs(State.errors) do
                if i > 20 then break end
                S("  " .. e)
            end
        end
        flushAll()
    end
    State.done = true
    CancelBtn.Text = "Fechar"
    CancelBtn.BackgroundColor3 = Color3.fromRGB(48, 48, 48)
    if cancelled then
        State.detail = "Cancelado. Arquivos parciais em Delta/Workspace/" .. Config.FolderName
    else
        State.detail = "Arquivos em Delta/Workspace/" .. Config.FolderName .. " (toque em Copiar caminhos)"
    end
end

task.spawn(function()
    local ok, err = pcall(function()
        initPhase()
        runPhase("Lendo o jogo", phaseScan)
        runPhase("Ambiente e personagem", phaseCharacter)
        runPhase("Remotes", phaseRemotes)
        runPhase("Inventario de scripts", phaseScripts)
        runPhase("Arvore de instancias", phaseTree)
        runPhase("Codigo dos scripts", phaseCode)
        runPhase("Modulos e ambientes", phaseModules)
        runPhase("Funcoes em memoria", phaseGC)
    end)
    if ok then
        finish(false)
    elseif err == CANCEL then
        finish(true)
    else
        State.errors[#State.errors + 1] = tostring(err)
        State.phase = "ERRO"
        State.detail = tostring(err)
        pcall(finish, true)
    end
end)
