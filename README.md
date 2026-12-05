-- Lemons-mapeamento v2.0 | MAPEADOR + GRAVADOR DE SESSAO (Roblox / Delta)
-- Generico: so API publica do Roblox + funcoes comuns de executor. Sem offsets e sem nomes de jogo.
-- Textos sem acento de proposito (o Delta mostrou acentos quebrados na tela).
--
-- FLUXO
--   [Mapear (so analise)]  roda as 9 fases e salva os arquivos 01 a 04.
--   [Gravar (analise + sessao)]  roda as 9 fases e CONTINUA gravando tudo que voce faz (05) ate
--        voce tocar em [Finalizar e salvar], que grava tambem a analise da sessao (06).
--   Durante a gravacao: [Marcar momento] cria uma marca na linha do tempo e um snapshot para comparar estados.
--
-- ARQUIVOS (pasta <workspace>/Lemons-mapeamento/, no Delta: Delta/Workspace/Lemons-mapeamento/)
--   *_01_resumo.txt   ambiente, personagem, controles, remotes, scripts, ferramentas, pontos de interesse
--   *_02_arvore.txt   arvore de instancias (repeticoes resumidas)
--   *_03_codigo.txt   codigo decompilado dos scripts do cliente
--   *_04_funcoes.txt  modulos, ambientes, funcoes em memoria, referencias cruzadas, indicios de anti-cheat
--   *_05_gravacao.txt linha do tempo da sessao (divide em _p2, _p3... se ficar grande)
--   *_06_analise.txt  resumo automatico da sessao: pistas, remotes, acao->reacao, mudancas, movimento, diffs
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local CollectionService = game:GetService("CollectionService")
local ContextActionService = game:GetService("ContextActionService")
local UserInputService = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Teams = game:GetService("Teams")
local GuiService = game:GetService("GuiService")
local ProximityPromptService = game:GetService("ProximityPromptService")

local LocalPlayer = Players.LocalPlayer
local VERSION = "2.0"

-- executar de novo cancela e remove a instancia anterior
local env = (getgenv and getgenv()) or _G
if env.LemonsMapUnload then pcall(env.LemonsMapUnload) end

local Config = {
    FolderName = "Lemons-mapeamento",
    FrameBudgetMs = 8,          -- ms de trabalho por frame. Maior = mais rapido, menos liso
    MaxDepth = 14,
    RepeatLimit = 6,            -- nomes iguais acima disso viram 1 linha + 1 representante
    ClassCollapseLimit = 60,    -- filhos da mesma classe acima disso viram um resumo
    MaxLinesPerService = 8000,
    PartAttributes = false,     -- ler atributos de BaseParts na arvore (mais lento)
    PoiSamples = 40,
    RedactPlayers = true,       -- nomes de jogadores viram <LP>, <P2>... em nomes e caminhos
    AttrCensusMax = 40000,      -- maximo de instancias examinadas no censo de atributos

    MaxSummaryChars = 300000,
    MaxTreeChars = 600000,
    MaxCodeChars = 1200000,
    MaxFuncChars = 600000,
    MaxAnalysisChars = 400000,
    RecordPartChars = 2500000,  -- tamanho de cada parte da gravacao
    MaxRecordParts = 8,

    Decompile = true,
    MaxDecompileScripts = 120,
    MaxScriptChars = 150000,
    DecompileTimeout = 6,
    Modules = true,
    GCScan = true,
    GCMaxFunctions = 6000,
    GCMaxPerSource = 60,
    GCConstantsShown = 20,
    XrefPerName = 8,
    XrefMaxLines = 1500,

    EquipTools = true,          -- equipa cada ferramenta por instantes para mapear as funcoes dela
    MaxTools = 12,
    MaxToolGC = 6,              -- varreduras de memoria (getgc) por ferramenta
    ToolEquipWait = 0.7,

    -- gravacao
    RecordRemotes = true,
    RecordInputs = true,
    RecordChanges = true,
    RecordMovement = true,
    RecordSpawns = true,
    RecordGui = true,
    SkipMovementKeys = true,    -- nao registra W A S D e setas
    RateLimitPerSec = 8,        -- eventos por segundo por tipo/chave antes de resumir como "suprimido"
    ArgDepth = 2,
    ArgMaxItems = 12,
    ArgStringMax = 80,
    MoveSampleInterval = 0.1,
    MovePeriodicLog = 1.0,
    TeleportThreshold = 40,     -- studs entre duas amostras para contar como teleporte
    SpeedSpike = 60,            -- variacao de velocidade entre amostras para contar como pico
    ReactionWindow = 1.5,       -- s depois de uma acao em que eventos contam como reacao
    MaxEventsMemory = 40000,
    MaxCorrelationActions = 300,
    ReactionsPerAction = 12,
    ValueWatchMax = 300,
    GuiWatchMax = 800,
    SnapshotDeep = true,
    AutosaveInterval = 2,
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
    getupvalues = (debug and debug.getupvalues) or getupvalues,
    hookmetamethod = hookmetamethod,
    getnamecallmethod = getnamecallmethod,
    checkcaller = checkcaller,
    newcclosure = newcclosure,
    getcallingscript = getcallingscript,
}

local State = {
    mode = "idle",              -- idle | analysis | recording | finalizing | done
    cancel = false,
    phaseIndex = 0,
    totalPhases = 9,
    phase = "Pronto",
    detail = "Escolha Mapear (so analise) ou Gravar (analise + sessao).",
    t0 = os.clock(),
    endTime = nil,
    errors = {},
    files = {},
    base = "",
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
local aliasCount = 1
local function aliasFor(p)
    local a = PlayerNames[p.Name]
    if a then return a end
    if p == LocalPlayer then
        a = "<LP>"
    else
        aliasCount += 1
        a = "<P" .. aliasCount .. ">"
    end
    PlayerNames[p.Name] = a
    PlayerNames[p.DisplayName] = a
    return a
end
local function buildPlayerNames()
    aliasFor(LocalPlayer)
    for _, p in ipairs(Players:GetPlayers()) do aliasFor(p) end
end
local function pname(p)
    return Config.RedactPlayers and aliasFor(p) or p.Name
end

local function cleanName(s)
    if Config.RedactPlayers and PlayerNames[s] then return PlayerNames[s] end
    return clip(s, 60)
end

local function redactText(s)
    s = tostring(s)
    if not Config.RedactPlayers then return s end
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
local function fmtInt(n)
    return math.floor(n + 0.5)
end
local function fmtClock(sec)
    return string.format("%02d:%02d", math.floor(sec / 60), math.floor(sec % 60))
end

local function prop(inst, name)
    local ok, v = pcall(function() return inst[name] end)
    if not ok then return "?" end
    return tostring(v)
end

local PathCache = setmetatable({}, { __mode = "k" })
local function shortPath(inst)
    local p = PathCache[inst]
    if p then return p end
    local ok, full = pcall(inst.GetFullName, inst)
    p = ok and full or tostring(inst)
    PathCache[inst] = p
    return p
end

local function teamNameOf(p)
    return p.Team and p.Team.Name or ""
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

local function upvalueList(fn)
    if not API.getupvalues then return nil end
    local ok, ups = pcall(API.getupvalues, fn)
    if ok and type(ups) == "table" then return ups end
    return nil
end

local function upvalueSummary(fn, maxN)
    local ups = upvalueList(fn)
    if not ups then return "" end
    local parts, n = {}, 0
    for k, v in pairs(ups) do
        n += 1
        if n <= maxN then
            local d
            if typeof(v) == "Instance" then
                d = "Instance:" .. v.ClassName .. ":" .. redactText(shortPath(v))
            else
                d = describeValue(v, 1)
            end
            parts[#parts + 1] = tostring(k) .. "=" .. d
        end
    end
    return table.concat(parts, ", ") .. (n > maxN and (", ...+" .. (n - maxN)) or "")
end

local function constantsOf(fn, maxN)
    local out = {}
    if not API.getconstants then return out end
    local ok, cs = pcall(API.getconstants, fn)
    if ok and type(cs) == "table" then
        for _, cv in pairs(cs) do
            if type(cv) == "string" and #cv >= 2 and #cv <= 40 and #out < maxN then
                out[#out + 1] = '"' .. clip(cv, 40) .. '"'
            end
        end
    end
    return out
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

local function newWriter(stem, maxChars, rotate)
    local w = { stem = stem, buf = {}, bufSize = 0, total = 0, max = maxChars, rotate = rotate or false,
        truncated = false, created = false, all = "", part = 1, paths = {}, lastFlush = os.clock() }

    local function currentPath()
        return Config.FolderName .. "/" .. w.stem .. (w.part > 1 and ("_p" .. w.part) or "") .. ".txt"
    end

    function w.flush()
        w.lastFlush = os.clock()
        if #w.buf == 0 then return end
        local data = table.concat(w.buf)
        w.buf = {}
        w.bufSize = 0
        local path = currentPath()
        local ok, err
        if not w.created then
            ok, err = pcall(API.writefile, path, data)
            w.created = ok
            w.all = data
            if ok then w.paths[#w.paths + 1] = path end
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
            if w.rotate and w.part < Config.MaxRecordParts then
                w.flush()
                w.part += 1
                w.total = 0
                w.created = false
                w.all = ""
                w.buf[#w.buf + 1] = "[continuacao: parte " .. w.part .. "]\n"
            else
                w.truncated = true
                w.buf[#w.buf + 1] = "[TRUNCADO: limite de tamanho do arquivo atingido]\n"
                w.flush()
                return false
            end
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
-- Painel
----------------------------------------------------------------------
local unload -- definido no fim
local UIActions = {}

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

local COLOR_GREEN = Color3.fromRGB(46, 140, 80)
local COLOR_RED = Color3.fromRGB(150, 40, 40)
local COLOR_GRAY = Color3.fromRGB(55, 55, 55)
local COLOR_ORANGE = Color3.fromRGB(170, 110, 20)
local COLOR_BLUE = Color3.fromRGB(40, 100, 170)

local Panel = Instance.new("Frame")
Panel.AnchorPoint = Vector2.new(0.5, 0)
Panel.Position = UDim2.new(0.5, 0, 0, 8)
Panel.Size = UDim2.fromOffset(310, 156)
Panel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Panel.Active = true
Panel.Parent = Gui
corner(Panel, 8)

local TitleBtn = Instance.new("TextButton")
TitleBtn.Position = UDim2.fromOffset(0, 0)
TitleBtn.Size = UDim2.fromOffset(310, 22)
TitleBtn.BackgroundTransparency = 1
TitleBtn.AutoButtonColor = false
TitleBtn.TextColor3 = Color3.new(1, 1, 1)
TitleBtn.Font = Enum.Font.GothamBold
TitleBtn.TextSize = 13
TitleBtn.Text = "Lemons-mapeamento v" .. VERSION .. " (segure p/ mover)"
TitleBtn.Parent = Panel

local function label(y, h, size, color, bold)
    local l = Instance.new("TextLabel")
    l.Position = UDim2.fromOffset(8, y)
    l.Size = UDim2.fromOffset(294, h)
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

local PhaseLabel = label(24, 18, 13, Color3.fromRGB(90, 220, 120), true)
local DetailLabel = label(43, 40, 11, Color3.fromRGB(180, 180, 180), false)

local BarBg = Instance.new("Frame")
BarBg.Position = UDim2.fromOffset(8, 86)
BarBg.Size = UDim2.fromOffset(294, 8)
BarBg.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
BarBg.BorderSizePixel = 0
BarBg.Parent = Panel
corner(BarBg, 4)
local BarFill = Instance.new("Frame")
BarFill.Size = UDim2.fromScale(0, 1)
BarFill.BackgroundColor3 = COLOR_GREEN
BarFill.BorderSizePixel = 0
BarFill.Parent = BarBg
corner(BarFill, 4)

local function makeButton(text, x, y, w, h, color)
    local b = Instance.new("TextButton")
    b.Position = UDim2.fromOffset(x, y)
    b.Size = UDim2.fromOffset(w, h)
    b.BackgroundColor3 = color
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 12
    b.Text = text
    b.Parent = Panel
    corner(b)
    return b
end
local BtnA = makeButton("", 8, 100, 144, 26, COLOR_GREEN)
local BtnB = makeButton("", 158, 100, 144, 26, COLOR_ORANGE)
local T1 = makeButton("", 8, 130, 96, 20, COLOR_GRAY)
local T2 = makeButton("", 107, 130, 96, 20, COLOR_GRAY)
local T3 = makeButton("", 206, 130, 96, 20, COLOR_GRAY)
for _, t in ipairs({ T1, T2, T3 }) do t.TextSize = 10 end

local function bindToggle(btn, label, key)
    local function refresh()
        btn.Text = label .. ": " .. (Config[key] and "ON" or "OFF")
        btn.BackgroundColor3 = Config[key] and COLOR_GREEN or COLOR_GRAY
    end
    btn.Activated:Connect(function()
        if State.mode ~= "idle" then return end
        Config[key] = not Config[key]
        refresh()
    end)
    refresh()
end
bindToggle(T1, "Ferramentas", "EquipTools")
bindToggle(T2, "Remotes", "RecordRemotes")
bindToggle(T3, "Movimento", "RecordMovement")

-- segurar o titulo e mover arrasta o painel
local PanelConns = {}
do
    local dragging, began, dragStart, startPos = false, nil, nil, nil
    TitleBtn.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1
            and input.UserInputType ~= Enum.UserInputType.Touch then
            return
        end
        dragging = true
        began = input
        dragStart = input.Position
        local abs = Panel.AbsolutePosition
        Panel.AnchorPoint = Vector2.new(0, 0)
        Panel.Position = UDim2.fromOffset(abs.X, abs.Y)
        startPos = abs
        local conn
        conn = input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                conn:Disconnect()
                dragging = false
            end
        end)
    end)
    PanelConns[#PanelConns + 1] = UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end
        local same = input == began
            or (began.UserInputType == Enum.UserInputType.MouseButton1
                and input.UserInputType == Enum.UserInputType.MouseMovement)
        if not same then return end
        local delta = input.Position - dragStart
        local screen = Gui.AbsoluteSize
        local size = Panel.AbsoluteSize
        Panel.Position = UDim2.fromOffset(
            math.clamp(startPos.X + delta.X, 0, math.max(0, screen.X - size.X)),
            math.clamp(startPos.Y + delta.Y, 0, math.max(0, screen.Y - size.Y)))
    end)
end

BtnA.Activated:Connect(function()
    local m = State.mode
    if m == "idle" then
        if UIActions.startMap then UIActions.startMap() end
    elseif m == "analysis" then
        State.cancel = true
    elseif m == "recording" then
        if UIActions.mark then UIActions.mark() end
    elseif m == "done" then
        if UIActions.copy then UIActions.copy() end
    end
end)
BtnB.Activated:Connect(function()
    local m = State.mode
    if m == "idle" then
        if UIActions.startRecord then UIActions.startRecord() end
    elseif m == "recording" then
        if UIActions.finish then UIActions.finish() end
    elseif m == "done" then
        if unload then unload() end
    end
end)

local uiAcc = 0
local uiConn = RunService.Heartbeat:Connect(function(dt)
    uiAcc += dt
    if uiAcc < 0.2 then return end
    uiAcc = 0
    local mode = State.mode
    local elapsed = (State.endTime or os.clock()) - State.t0
    if mode == "idle" then
        PhaseLabel.Text = "Pronto"
        BarFill.Size = UDim2.fromScale(0, 1)
        BarFill.BackgroundColor3 = COLOR_GREEN
        BtnA.Text, BtnA.BackgroundColor3, BtnA.Visible = "Mapear (so analise)", COLOR_GREEN, true
        BtnB.Text, BtnB.BackgroundColor3, BtnB.Visible = "Gravar (analise + sessao)", COLOR_ORANGE, true
    elseif mode == "analysis" then
        PhaseLabel.Text = string.format("[%d/%d] %s  %.1fs", State.phaseIndex, State.totalPhases, State.phase, elapsed)
        BarFill.Size = UDim2.fromScale(math.clamp((State.phaseIndex - 1) / State.totalPhases, 0, 1), 1)
        BtnA.Text, BtnA.BackgroundColor3, BtnA.Visible = "Cancelar", COLOR_RED, true
        BtnB.Visible = false
    elseif mode == "recording" then
        PhaseLabel.Text = "GRAVANDO a sessao..."
        BarFill.Size = UDim2.fromScale(1, 1)
        BarFill.BackgroundColor3 = COLOR_RED
        BtnA.Text, BtnA.BackgroundColor3, BtnA.Visible = "Marcar momento", COLOR_BLUE, true
        BtnB.Text, BtnB.BackgroundColor3, BtnB.Visible = "Finalizar e salvar", COLOR_GREEN, true
    elseif mode == "finalizing" then
        PhaseLabel.Text = "Finalizando: " .. State.phase
        BarFill.BackgroundColor3 = COLOR_ORANGE
        BtnA.Visible = false
        BtnB.Visible = false
    else
        PhaseLabel.Text = string.format("Concluido em %s", fmtClock(elapsed))
        BarFill.Size = UDim2.fromScale(1, 1)
        BarFill.BackgroundColor3 = COLOR_GREEN
        BtnA.Text, BtnA.BackgroundColor3, BtnA.Visible = "Copiar caminhos", COLOR_GRAY, true
        BtnB.Text, BtnB.BackgroundColor3, BtnB.Visible = "Fechar", COLOR_RED, true
    end
    T1.Visible, T2.Visible, T3.Visible = mode == "idle", mode == "idle", mode == "idle"
    DetailLabel.Text = State.detail
end)

----------------------------------------------------------------------
-- Personagem controlado (segue o CameraSubject, depois o Character)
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
        t[#t + 1] = "value=" .. (typeof(v) == "Instance" and redactText(shortPath(v)) or clip(v, 40))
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
            walk(g[1], depth + 2, ctx)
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
-- Conjuntos de classes e coleta global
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
-- classes sem atributos interessantes (pula no censo para ganhar tempo)
local ATTR_SKIP = {}
for _, c in ipairs({ "Part", "MeshPart", "UnionOperation", "WedgePart", "CornerWedgePart", "TrussPart",
    "Decal", "Texture", "Attachment", "Weld", "WeldConstraint", "Motor6D", "SpecialMesh", "BlockMesh",
    "ParticleEmitter", "Beam", "Trail", "Sound", "PointLight", "SurfaceLight", "SpotLight", "Fire",
    "Smoke", "Sparkles", "SurfaceAppearance", "TouchTransmitter" }) do
    ATTR_SKIP[c] = true
end
-- classes e nomes que merecem registro quando aparecem no mundo durante a gravacao
local SPAWN_CLASSES = {
    Tool = true, ProximityPrompt = true, ClickDetector = true, Seat = true, VehicleSeat = true,
    SpawnLocation = true, ForceField = true, Humanoid = true, Explosion = true,
}
local INTEREST_NAMES = {
    "drop", "gun", "knife", "weapon", "coin", "item", "pickup", "loot", "collect", "crate", "chest",
    "key", "door", "trap", "enemy", "boss", "npc", "zone", "checkpoint", "finish", "kill", "lava",
    "spawn", "reward", "bomb", "projectile", "bullet", "arrow", "heal", "buff",
}

local Collected = {
    classCounts = {}, perService = {}, scripts = {}, remotes = {}, poi = {}, services = {},
    sortedScripts = {}, valueList = {}, tagCounts = {},
}
local AttrCensus = {} -- [nome] = { n, classes, nclasses, sample }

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
        return "value=" .. (typeof(v) == "Instance" and redactText(shortPath(v)) or clip(v, 40))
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
    local attrBudget = Config.AttrCensusMax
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
                    if #Collected.valueList < Config.ValueWatchMax then
                        Collected.valueList[#Collected.valueList + 1] = d
                    end
                end
                if attrBudget > 0 and not ATTR_SKIP[cls] then
                    attrBudget -= 1
                    local okA, attrs = pcall(d.GetAttributes, d)
                    if okA then
                        for k, v in pairs(attrs) do
                            local e = AttrCensus[k]
                            if not e then
                                e = { n = 0, classes = {}, nclasses = 0, sample = clip(v, 24) }
                                AttrCensus[k] = e
                            end
                            e.n += 1
                            if not e.classes[cls] and e.nclasses < 6 then
                                e.classes[cls] = true
                                e.nclasses += 1
                            end
                        end
                    end
                end
                if i % 256 == 0 then tick() end
            end
        else
            Collected.perService[svc.Name] = -1
        end
    end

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

    local okT, tags = pcall(CollectionService.GetAllTags, CollectionService)
    if okT and type(tags) == "table" and #tags > 0 then
        S("== TAGS (CollectionService) ==")
        for i, tag in ipairs(tags) do
            local okG, tagged = pcall(CollectionService.GetTagged, CollectionService, tag)
            Collected.tagCounts[tag] = okG and #tagged or -1
            if i <= 80 then
                local sample = ""
                if okG and tagged[1] then sample = redactText(shortPath(tagged[1])) end
                S("  " .. clip(tag, 40) .. ": " .. (okG and #tagged or -1) .. " (ex: " .. sample .. ")")
            end
            tick()
        end
        if #tags > 80 then S("  ... +" .. (#tags - 80) .. " tags") end
        S("")
    end

    -- censo de atributos
    local arows = {}
    for name, e in pairs(AttrCensus) do arows[#arows + 1] = { name = name, e = e } end
    table.sort(arows, function(a, b) return a.e.n > b.e.n end)
    if #arows > 0 then
        S("== ATRIBUTOS ENCONTRADOS (censo por nome; fora de BaseParts comuns) ==")
        for i = 1, math.min(#arows, 100) do
            local classes = {}
            for c in pairs(arows[i].e.classes) do classes[#classes + 1] = c end
            table.sort(classes)
            S(string.format("  %s: %d (classes: %s; ex: %s)", clip(arows[i].name, 40), arows[i].e.n,
                table.concat(classes, ","), arows[i].e.sample))
        end
        if #arows > 100 then S("  ... +" .. (#arows - 100) .. " nomes") end
        S("")
    end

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
-- Handlers de sinais (getconnections)
----------------------------------------------------------------------
local function getSignal(obj, name)
    local ok, sig = pcall(function() return obj[name] end)
    if ok and sig then return sig end
    return nil
end

-- devolve lista de textos "nome @ origem:linha", total de conexoes e quantas sao do executor
local function handlersOf(signal, maxN)
    if not API.getconnections then return nil, "getconnections indisponivel" end
    local ok, conns = pcall(API.getconnections, signal)
    if not ok or type(conns) ~= "table" then return nil, "falhou" end
    local out, execCount = {}, 0
    for i = 1, #conns do
        local f
        pcall(function() f = conns[i].Function end)
        if f and API.isexecutorclosure and API.isexecutorclosure(f) then
            execCount += 1
        elseif #out < maxN then
            local info = fnInfo(f)
            out[#out + 1] = info and string.format("%s @ %s:%s", tostring(info.name or "?"),
                redactText(info.source), tostring(info.line or "?")) or "(sem info)"
        end
    end
    return out, #conns - execCount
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
        S("Modelo: " .. redactText(shortPath(char)) .. " | e o LocalPlayer.Character: " .. tostring(char == LocalPlayer.Character))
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

    S("== ENTRADA: funcoes conectadas aos eventos (getconnections; as do executor ficam de fora) ==")
    if not API.getconnections then
        S("  getconnections indisponivel")
    else
        local mouse = LocalPlayer:GetMouse()
        local defs = {
            { "UserInputService.InputBegan", getSignal(UserInputService, "InputBegan") },
            { "UserInputService.InputEnded", getSignal(UserInputService, "InputEnded") },
            { "UserInputService.JumpRequest", getSignal(UserInputService, "JumpRequest") },
            { "UserInputService.TouchTapInWorld", getSignal(UserInputService, "TouchTapInWorld") },
            { "Mouse.Button1Down", getSignal(mouse, "Button1Down") },
            { "Mouse.Button1Up", getSignal(mouse, "Button1Up") },
            { "ProximityPromptService.PromptTriggered", getSignal(ProximityPromptService, "PromptTriggered") },
        }
        for _, d in ipairs(defs) do
            if d[2] then
                local hs, total = handlersOf(d[2], 10)
                S("  " .. d[1] .. ": " .. tostring(total) .. ((hs and #hs > 0) and (" -> " .. table.concat(hs, " | ")) or ""))
            end
        end
    end
    S("")
end

----------------------------------------------------------------------
-- Remotes e handlers
----------------------------------------------------------------------
local function phaseRemotes()
    S("== REMOTES E BINDABLES (" .. #Collected.remotes .. ") ==")
    for i, r in ipairs(Collected.remotes) do
        if i > 500 then
            S("  ... +" .. (#Collected.remotes - 500) .. " omitidos")
            break
        end
        S("  [" .. r.ClassName .. "] " .. redactText(shortPath(r)))
        local cls = r.ClassName
        if cls == "RemoteEvent" or cls == "UnreliableRemoteEvent" then
            local hs, total = handlersOf(r.OnClientEvent, 6)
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
local AC_NAME_WORDS = { "anticheat", "anti_cheat", "anti-cheat", "antiexploit", "anti_exploit", "exploit", "cheat" }
local acScripts = {}

local function phaseScripts()
    local items = {}
    for i, s in ipairs(Collected.scripts) do
        local path = shortPath(s)
        if s.Parent == nil then path = "<nil>." .. s.Name end
        local cls = s.ClassName
        local prio = 50
        if string.find(path, "PlayerScripts", 1, true) then
            prio = 10
        elseif string.find(path, "Backpack", 1, true) then
            prio = 9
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
        local lp = string.lower(path)
        for _, w in ipairs(AC_NAME_WORDS) do
            if string.find(lp, w, 1, true) then
                acScripts[#acScripts + 1] = redactText(path)
                break
            end
        end
        items[#items + 1] = { inst = s, path = path, cls = cls, prio = prio, default = isDefaultScript(path) }
        if i % 256 == 0 then tick() end
    end
    table.sort(items, function(a, b)
        if a.prio ~= b.prio then return a.prio < b.prio end
        return a.path < b.path
    end)
    Collected.sortedScripts = items

    S("== INVENTARIO DE SCRIPTS (" .. #items .. ") ==")
    S("(prioridade menor = mais provavel de controlar o personagem/UI/ferramentas no cliente; Script de servidor nao tem codigo visivel)")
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
-- Ferramentas: equipa cada uma por instantes para as funcoes dela existirem na memoria
----------------------------------------------------------------------
local function gcScanMatching(patterns, maxFuncs)
    if not API.getgc then return nil end
    local ok, list = pcall(API.getgc, false)
    if not ok or type(list) ~= "table" then return nil end
    local out = {}
    for i = 1, #list do
        local fn = list[i]
        if type(fn) == "function" then
            local isC = API.iscclosure and API.iscclosure(fn)
            if not isC then
                local info = fnInfo(fn)
                if info and info.source ~= "" then
                    for _, pre in ipairs(patterns) do
                        if string.find(info.source, pre, 1, true) then
                            out[#out + 1] = { fn = fn, info = info }
                            break
                        end
                    end
                end
            end
        end
        if #out >= maxFuncs then break end
        if i % 64 == 0 then tick() end
    end
    return out
end

local function toolSummary(tool)
    local kids = {}
    for _, k in ipairs(tool:GetChildren()) do
        kids[#kids + 1] = k.ClassName .. ":" .. cleanName(k.Name)
        if #kids >= 14 then break end
    end
    local attrs = {}
    local ok, a = pcall(tool.GetAttributes, tool)
    if ok then
        for k, v in pairs(a) do
            attrs[#attrs + 1] = clip(k, 24) .. "=" .. clip(v, 24)
            if #attrs >= 10 then break end
        end
    end
    local tags = CollectionService:GetTags(tool)
    return string.format("%s | pai=%s | filhos: %s | atributos: %s | tags: %s | RequiresHandle=%s CanBeDropped=%s ToolTip=%s",
        cleanName(tool.Name), cleanName(tool.Parent and tool.Parent.Name or "nil"), table.concat(kids, ", "),
        table.concat(attrs, ", "), table.concat(tags, ","), prop(tool, "RequiresHandle"),
        prop(tool, "CanBeDropped"), clip(prop(tool, "ToolTip"), 30))
end

local function phaseTools()
    S("== FERRAMENTAS ==")
    local char, hum = getRig()
    local tools = {}
    if char then
        for _, c in ipairs(char:GetChildren()) do if c:IsA("Tool") then tools[#tools + 1] = c end end
    end
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    if bp then
        for _, c in ipairs(bp:GetChildren()) do if c:IsA("Tool") then tools[#tools + 1] = c end end
    end
    local spNames = {}
    for _, c in ipairs(game:GetService("StarterPack"):GetChildren()) do
        spNames[#spNames + 1] = c.ClassName .. ":" .. cleanName(c.Name)
    end
    S("StarterPack: " .. (#spNames > 0 and table.concat(spNames, ", ") or "vazio"))
    S("Ferramentas do jogador (personagem + mochila): " .. #tools)
    for _, t in ipairs(tools) do S("  " .. toolSummary(t)) end
    if #tools == 0 then
        S("")
        return
    end
    if not Config.EquipTools then
        S("Equipar ferramentas: desligado.")
        S("")
        return
    end
    if not hum or hum.Health <= 0 then
        S("Sem Humanoid vivo: nao foi possivel equipar ferramentas.")
        S("")
        return
    end

    local prev
    if char then
        for _, c in ipairs(char:GetChildren()) do
            if c:IsA("Tool") then
                prev = c
                break
            end
        end
    end

    local f = W.func
    f.add("== FERRAMENTAS: funcoes vivas e eventos com a ferramenta equipada ==")
    local scans = 0
    local mouse = LocalPlayer:GetMouse()
    for i, tool in ipairs(tools) do
        if i > Config.MaxTools then break end
        setDetail("equipando " .. clip(tool.Name, 30))
        pcall(function() hum:EquipTool(tool) end)
        local t0 = os.clock()
        while tool.Parent ~= char and os.clock() - t0 < 0.8 do
            task.wait(0.05)
            tick()
        end
        if tool.Parent ~= char then
            S("-- " .. cleanName(tool.Name) .. ": nao equipou (o jogo pode impedir)")
            f.add("### Ferramenta " .. cleanName(tool.Name) .. ": nao equipou")
        else
            local w0 = os.clock()
            while os.clock() - w0 < Config.ToolEquipWait do
                task.wait(0.05)
                tick()
            end
            S("-- equipada e mapeada: " .. cleanName(tool.Name))
            f.add("### Ferramenta " .. cleanName(tool.Name))

            -- eventos conectados com a ferramenta equipada (revela quem trata o clique)
            local defs = {
                { "Mouse.Button1Down", getSignal(mouse, "Button1Down") },
                { "Mouse.Button1Up", getSignal(mouse, "Button1Up") },
                { "UserInputService.InputBegan", getSignal(UserInputService, "InputBegan") },
                { "Tool.Activated", getSignal(tool, "Activated") },
                { "Tool.Unequipped", getSignal(tool, "Unequipped") },
            }
            for _, d in ipairs(defs) do
                if d[2] then
                    local hs, total = handlersOf(d[2], 8)
                    f.add("  " .. d[1] .. ": " .. tostring(total) .. ((hs and #hs > 0) and (" -> " .. table.concat(hs, " | ")) or ""))
                end
            end

            -- funcoes vivas dos scripts da ferramenta
            local patterns = {}
            for _, d in ipairs(tool:GetDescendants()) do
                if d:IsA("LuaSourceContainer") then
                    patterns[#patterns + 1] = (d.Parent and d.Parent.Name or "") .. "." .. d.Name
                end
            end
            if #patterns > 0 and scans < Config.MaxToolGC and API.getgc then
                scans += 1
                setDetail("memoria da ferramenta: " .. clip(tool.Name, 30))
                local found = gcScanMatching(patterns, 80)
                if found then
                    f.add("  funcoes dos scripts da ferramenta: " .. #found)
                    for _, e in ipairs(found) do
                        local consts = constantsOf(e.fn, Config.GCConstantsShown)
                        local ups = upvalueSummary(e.fn, 8)
                        f.add(string.format("    %s L%s p%s u%s%s%s", tostring(e.info.name or "?"),
                            tostring(e.info.line or "?"), tostring(e.info.params or "?"), tostring(e.info.nups or "?"),
                            #consts > 0 and (" consts: " .. table.concat(consts, ",")) or "",
                            ups ~= "" and (" | upvalues: " .. redactText(ups)) or ""))
                    end
                else
                    f.add("  getgc indisponivel ou falhou")
                end
            end
        end
        S("")
    end

    pcall(function() hum:UnequipTools() end)
    if prev and prev.Parent ~= char then pcall(function() hum:EquipTool(prev) end) end
    f.add("")
    f.flush()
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
    S("Codigo decompilado: " .. done .. " scripts, " .. failed .. " falhas (ver 03_codigo).")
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
                local path = shortPath(m)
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
-- Funcoes em memoria (GC), referencias cruzadas e indicios de anti-cheat
----------------------------------------------------------------------
local function buildKnown()
    local known = {}
    for _, r in ipairs(Collected.remotes) do
        if #r.Name >= 3 then known[r.Name] = known[r.Name] or "remote" end
    end
    for tag in pairs(Collected.tagCounts) do
        if #tag >= 3 then known[tag] = known[tag] or "tag" end
    end
    for _, t in ipairs(Teams:GetChildren()) do
        if #t.Name >= 2 then known[t.Name] = known[t.Name] or "time" end
    end
    for name in pairs(AttrCensus) do
        if #name >= 3 then known[name] = known[name] or "atributo" end
    end
    return known
end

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

    local known = buildKnown()
    local xref, xrefOrder = {}, {}
    local function addXref(name, kind, info, how)
        local e = xref[name]
        if not e then
            e = { kind = kind, n = 0, list = {} }
            xref[name] = e
            xrefOrder[#xrefOrder + 1] = name
        end
        e.n += 1
        if #e.list < Config.XrefPerName then
            e.list[#e.list + 1] = string.format("%s:L%s %s%s", redactText(info.source), tostring(info.line or "?"),
                tostring(info.name or "?"), how and (" (" .. how .. ")") or "")
        end
    end
    local acHints = {}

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

                    local consts = {}
                    local seenKnown = {}
                    local hasKick, hasBan, hasCheat, hasMag, hasWalk = false, false, false, false, false
                    if API.getconstants then
                        local okc, cs = pcall(API.getconstants, fn)
                        if okc and type(cs) == "table" then
                            for _, cv in pairs(cs) do
                                if type(cv) == "string" then
                                    local len = #cv
                                    if len >= 2 and len <= 40 and #consts < Config.GCConstantsShown then
                                        consts[#consts + 1] = '"' .. clip(cv, 40) .. '"'
                                    end
                                    if len >= 2 and len <= 60 then
                                        local kind = known[cv]
                                        if kind and not seenKnown[cv] then
                                            seenKnown[cv] = true
                                            addXref(cv, kind, info)
                                        end
                                        if cv == "Kick" then
                                            hasKick = true
                                        elseif cv == "Ban" or cv == "BanAsync" then
                                            hasBan = true
                                        elseif cv == "Magnitude" then
                                            hasMag = true
                                        elseif cv == "WalkSpeed" then
                                            hasWalk = true
                                        end
                                        local lc = string.lower(cv)
                                        if string.find(lc, "cheat", 1, true) or string.find(lc, "exploit", 1, true) then
                                            hasCheat = true
                                        end
                                    end
                                end
                            end
                        end
                    end

                    local ups = upvalueList(fn)
                    if ups then
                        local cnt = 0
                        for _, uv in pairs(ups) do
                            cnt += 1
                            if cnt > 30 then break end
                            if typeof(uv) == "Instance" and REMOTE_CLASSES[uv.ClassName] then
                                addXref(uv.Name, "remote", info, "upvalue")
                            end
                        end
                    end

                    if hasKick or hasBan or hasCheat or (hasMag and hasWalk) then
                        if #acHints < 80 then
                            local why = {}
                            if hasKick then why[#why + 1] = "usa Kick" end
                            if hasBan then why[#why + 1] = "usa Ban" end
                            if hasCheat then why[#why + 1] = "texto cheat/exploit" end
                            if hasMag and hasWalk then why[#why + 1] = "Magnitude + WalkSpeed (possivel checagem de velocidade)" end
                            acHints[#acHints + 1] = string.format("%s:L%s %s | %s", redactText(info.source),
                                tostring(info.line or "?"), tostring(info.name or "?"), table.concat(why, "; "))
                        end
                    end

                    if #g.entries < Config.GCMaxPerSource then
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

    -- referencias cruzadas
    f.add("== REFERENCIAS CRUZADAS ==")
    f.add("Nomes conhecidos (remotes, tags, times, atributos) usados como constante ou upvalue por funcoes do jogo.")
    f.add("Pode haver coincidencias entre nomes comuns; confirme no 03_codigo.")
    table.sort(xrefOrder, function(a, b) return xref[a].n > xref[b].n end)
    local lines = 0
    for _, name in ipairs(xrefOrder) do
        if lines >= Config.XrefMaxLines or f.truncated then break end
        local e = xref[name]
        f.add("### " .. clip(name, 60) .. " [" .. e.kind .. "] (" .. e.n .. " funcoes)")
        lines += 1
        for _, l in ipairs(e.list) do
            f.add("    " .. l)
            lines += 1
        end
    end
    f.add("")
    S("Referencias cruzadas: " .. #xrefOrder .. " nomes ligados a funcoes (ver 04_funcoes).")

    -- indicios de anti-cheat
    f.add("== INDICIOS DE ANTI-CHEAT (heuristica; pode haver falsos positivos) ==")
    if #acScripts == 0 and #acHints == 0 then
        f.add("nenhum indicio encontrado nos nomes de scripts nem nas constantes das funcoes do cliente.")
    end
    for _, p in ipairs(acScripts) do f.add("script com nome suspeito: " .. p) end
    for _, h in ipairs(acHints) do f.add("funcao: " .. h) end
    f.add("(O anti-cheat pode estar no servidor, onde nao ha como ver.)")
    f.add("")
    S("Indicios de anti-cheat: " .. (#acScripts + #acHints) .. " (ver 04_funcoes).")
    S("Funcoes em memoria: " .. total .. " em " .. #srcOrder .. " scripts (ver 04_funcoes).")
end

----------------------------------------------------------------------
-- Estado da gravacao (declarado aqui porque os snapshots usam o tempo da sessao)
----------------------------------------------------------------------
local Rec = {
    active = false, t0 = 0,
    ring = {}, ringN = 0, counters = {}, limiter = {}, suppressed = 0,
    conns = {}, charConns = {}, remoteConns = {},
    outStats = {}, inStats = {}, guiStats = {}, keyStats = {}, toolStats = {}, attrStats = {},
    teamStats = {}, valStats = {}, uiStats = {}, spawnStats = {}, promptStats = {},
    playerState = {}, markers = 0, spawnAgg = {}, snapBusy = false, guiWatched = 0, jumps = 0,
    touches = setmetatable({}, { __mode = "k" }),
    guiSeen = setmetatable({}, { __mode = "k" }),
    toolSeen = setmetatable({}, { __mode = "k" }),
}
local Snapshots = {}

----------------------------------------------------------------------
-- Snapshots (comparar estados)
----------------------------------------------------------------------
local function takeSnapshot(label)
    local snap = { label = label, t = os.clock() - ((Rec.t0 ~= 0) and Rec.t0 or State.t0),
        top = {}, counts = {}, classes = {}, remotes = {}, scripts = {}, tags = {}, players = {},
        gui = {}, tools = {}, attrs = {} }

    for _, name in ipairs({ "Workspace", "ReplicatedStorage", "Lighting" }) do
        local ok, svc = pcall(game.GetService, game, name)
        if ok and svc then
            local set = {}
            for _, c in ipairs(svc:GetChildren()) do set[c.ClassName .. ":" .. cleanName(c.Name)] = true end
            snap.top[name] = set
        end
    end

    for _, name in ipairs({ "Workspace", "ReplicatedStorage", "Players" }) do
        local ok, svc = pcall(game.GetService, game, name)
        if ok and svc then
            local okd, list = pcall(svc.GetDescendants, svc)
            if okd then
                snap.counts[name] = #list
                if Config.SnapshotDeep then
                    for i = 1, #list do
                        local d = list[i]
                        local cls = d.ClassName
                        snap.classes[cls] = (snap.classes[cls] or 0) + 1
                        if REMOTE_CLASSES[cls] then
                            snap.remotes[redactText(shortPath(d))] = true
                        elseif SCRIPT_CLASSES[cls] then
                            snap.scripts[redactText(shortPath(d))] = true
                        end
                        if i % 256 == 0 then tick() end
                    end
                end
            end
        end
    end

    local okT, tags = pcall(CollectionService.GetAllTags, CollectionService)
    if okT and type(tags) == "table" then
        for _, tag in ipairs(tags) do
            local okG, tagged = pcall(CollectionService.GetTagged, CollectionService, tag)
            snap.tags[tag] = okG and #tagged or -1
        end
    end

    for _, p in ipairs(Players:GetPlayers()) do
        snap.players[pname(p)] = teamNameOf(p) ~= "" and teamNameOf(p) or "-"
    end

    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if pg then
        for _, sg in ipairs(pg:GetChildren()) do
            if sg:IsA("ScreenGui") and sg.Enabled then
                snap.gui[sg.Name] = true
                for _, c in ipairs(sg:GetChildren()) do
                    if c:IsA("GuiObject") and c.Visible then snap.gui[sg.Name .. "." .. c.Name] = true end
                end
            end
        end
    end

    local char = LocalPlayer.Character
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    for _, container in ipairs({ char or false, bp or false }) do
        if container then
            for _, c in ipairs(container:GetChildren()) do
                if c:IsA("Tool") then snap.tools[cleanName(c.Name) .. (container == char and " (equipada)" or "")] = true end
            end
        end
    end

    for _, inst in ipairs({ LocalPlayer, char or workspace, workspace, ReplicatedStorage }) do
        local ok, a = pcall(inst.GetAttributes, inst)
        if ok then for k in pairs(a) do snap.attrs[clip(k, 40)] = true end end
    end
    return snap
end

local function diffSets(lines, title, a, b, limit)
    local added, removed = {}, {}
    for k in pairs(b) do if not a[k] then added[#added + 1] = k end end
    for k in pairs(a) do if not b[k] then removed[#removed + 1] = k end end
    table.sort(added)
    table.sort(removed)
    for i = 1, math.min(#added, limit) do lines[#lines + 1] = "  + " .. title .. ": " .. added[i] end
    if #added > limit then lines[#lines + 1] = "  + " .. title .. ": ...+" .. (#added - limit) end
    for i = 1, math.min(#removed, limit) do lines[#lines + 1] = "  - " .. title .. ": " .. removed[i] end
    if #removed > limit then lines[#lines + 1] = "  - " .. title .. ": ...+" .. (#removed - limit) end
end

local function diffCounts(lines, title, a, b, minDelta, limit)
    local rows = {}
    for k, v in pairs(b) do
        local old = a[k] or 0
        local d = v - old
        if math.abs(d) >= minDelta and math.abs(d) >= old * 0.05 then
            rows[#rows + 1] = { k = k, old = old, new = v, d = d }
        end
    end
    for k, v in pairs(a) do
        if b[k] == nil and v >= minDelta then rows[#rows + 1] = { k = k, old = v, new = 0, d = -v } end
    end
    table.sort(rows, function(x, y) return math.abs(x.d) > math.abs(y.d) end)
    for i = 1, math.min(#rows, limit) do
        local r = rows[i]
        lines[#lines + 1] = string.format("  ~ %s %s: %d -> %d (%+d)", title, tostring(r.k), r.old, r.new, r.d)
    end
end

local function diffSnapshots(a, b)
    local lines = {}
    lines[#lines + 1] = string.format("-- %s (+%.1f s) -> %s (+%.1f s)", a.label, a.t, b.label, b.t)
    for name, setB in pairs(b.top) do diffSets(lines, "filho de " .. name, a.top[name] or {}, setB, 25) end
    diffCounts(lines, "total", a.counts, b.counts, 5, 10)
    diffCounts(lines, "classe", a.classes, b.classes, 5, 25)
    diffCounts(lines, "tag", a.tags, b.tags, 1, 25)
    diffSets(lines, "remote", a.remotes, b.remotes, 20)
    diffSets(lines, "script", a.scripts, b.scripts, 20)
    diffSets(lines, "interface visivel", a.gui, b.gui, 25)
    diffSets(lines, "ferramenta", a.tools, b.tools, 15)
    diffSets(lines, "atributo presente", a.attrs, b.attrs, 20)
    for p, team in pairs(b.players) do
        local old = a.players[p]
        if old == nil then
            lines[#lines + 1] = "  + jogador " .. p .. " (" .. team .. ")"
        elseif old ~= team then
            lines[#lines + 1] = "  ~ jogador " .. p .. ": " .. old .. " -> " .. team
        end
    end
    for p in pairs(a.players) do
        if b.players[p] == nil then lines[#lines + 1] = "  - jogador " .. p end
    end
    if #lines == 1 then lines[#lines + 1] = "  (sem diferencas relevantes)" end
    return lines
end

----------------------------------------------------------------------
-- Gravador de sessao
----------------------------------------------------------------------
local function recConn(c)
    Rec.conns[#Rec.conns + 1] = c
    return c
end

-- registra um evento. flag: "A" = acao do usuario, "R" = possivel reacao do ambiente
local function rec(kind, text, key, flag, t)
    if not Rec.active then return end
    local rel = (t or os.clock()) - Rec.t0
    W.rec.add(string.format("[+%.3f] %s | %s", rel, kind, text))
    Rec.counters[kind] = (Rec.counters[kind] or 0) + 1
    local cap = Config.MaxEventsMemory
    Rec.ring[(Rec.ringN % cap) + 1] = { t = rel, kind = kind, text = text, key = key, flag = flag }
    Rec.ringN += 1
end

-- limite de taxa por chave: acima de N por segundo, apenas conta
local function allow(key)
    local sec = math.floor(os.clock())
    local e = Rec.limiter[key]
    if not e then
        e = { sec = sec, n = 0, supp = 0 }
        Rec.limiter[key] = e
    end
    if e.sec ~= sec then
        if e.supp > 0 then rec("SUPRIMIDO", key .. " x" .. e.supp .. " no segundo anterior") end
        e.sec, e.n, e.supp = sec, 0, 0
    end
    e.n += 1
    if e.n > Config.RateLimitPerSec then
        e.supp += 1
        Rec.suppressed += 1
        return false
    end
    return true
end

local function argToString(v, depth)
    local t = typeof(v)
    if t == "string" then
        return '"' .. redactText(clip(v, Config.ArgStringMax)) .. '"'
    elseif t == "number" then
        return tostring(math.floor(v * 1000 + 0.5) / 1000)
    elseif t == "boolean" or t == "nil" then
        return tostring(v)
    elseif t == "Instance" then
        return "<" .. v.ClassName .. " " .. redactText(shortPath(v)) .. ">"
    elseif t == "Vector3" then
        return "V3(" .. fmtV3(v) .. ")"
    elseif t == "CFrame" then
        return "CF(" .. fmtV3(v.Position) .. ")"
    elseif t == "Vector2" then
        return "V2(" .. fmt(v.X) .. "," .. fmt(v.Y) .. ")"
    elseif t == "EnumItem" then
        return tostring(v)
    elseif t == "table" then
        if depth >= Config.ArgDepth then return "{...}" end
        local parts, n = {}, 0
        local ok = pcall(function()
            for k, val in pairs(v) do
                n += 1
                if n <= Config.ArgMaxItems then
                    parts[#parts + 1] = (type(k) == "number" and "" or (clip(k, 24) .. "=")) .. argToString(val, depth + 1)
                end
            end
        end)
        if not ok then return "{erro}" end
        return "{" .. table.concat(parts, ", ") .. (n > Config.ArgMaxItems and (", ...+" .. (n - Config.ArgMaxItems)) or "") .. "}"
    end
    return t
end

local function argsString(packed)
    local parts = {}
    for i = 1, math.min(packed.n, Config.ArgMaxItems) do parts[#parts + 1] = argToString(packed[i], 0) end
    if packed.n > Config.ArgMaxItems then parts[#parts + 1] = "...+" .. (packed.n - Config.ArgMaxItems) end
    return table.concat(parts, ", ")
end

-- chamadas do cliente para o servidor
local function onOutgoing(remote, method, packed, caller, t)
    if not Rec.active or typeof(remote) ~= "Instance" then return end
    local path = redactText(shortPath(remote))
    local callerStr = caller and redactText(shortPath(caller)) or "?"
    local st = Rec.outStats[path]
    if not st then
        st = { n = 0, callers = {}, samples = {}, method = method }
        Rec.outStats[path] = st
    end
    st.n += 1
    st.callers[callerStr] = (st.callers[callerStr] or 0) + 1
    if allow("OUT:" .. path) then
        local a = argsString(packed)
        rec("OUT", string.format("%s:%s(%s) chamado por %s", path, method, a, callerStr), "OUT:" .. path, "R", t)
        if #st.samples < 4 then st.samples[#st.samples + 1] = clip(a, 100) end
    end
end

local Hook = { installed = false }
local function installHook()
    if Hook.installed then return true end
    if not (API.hookmetamethod and API.getnamecallmethod) then
        return false, "hookmetamethod/getnamecallmethod indisponivel"
    end
    local wrap = API.newcclosure or function(f) return f end
    local ok, err = pcall(function()
        local old
        old = API.hookmetamethod(game, "__namecall", wrap(function(self, ...)
            local method = API.getnamecallmethod()
            if Rec.active and (method == "FireServer" or method == "InvokeServer")
                and not (API.checkcaller and API.checkcaller()) then
                local packed = table.pack(...)
                local caller
                if API.getcallingscript then
                    local okc, s = pcall(API.getcallingscript)
                    if okc then caller = s end
                end
                task.defer(onOutgoing, self, method, packed, caller, os.clock())
            end
            return old(self, ...)
        end))
    end)
    if not ok then return false, tostring(err) end
    Hook.installed = true
    return true
end

-- eventos do servidor para o cliente
local function watchRemote(r)
    if Rec.remoteConns[r] then return end
    local cls = r.ClassName
    if cls ~= "RemoteEvent" and cls ~= "UnreliableRemoteEvent" then return end
    Rec.remoteConns[r] = r.OnClientEvent:Connect(function(...)
        if not Rec.active then return end
        local t = os.clock()
        local path = redactText(shortPath(r))
        local st = Rec.inStats[path]
        if not st then
            st = { n = 0, samples = {} }
            Rec.inStats[path] = st
        end
        st.n += 1
        if allow("IN:" .. path) then
            local a = argsString(table.pack(...))
            rec("IN", path .. " (" .. a .. ")", "IN:" .. path, "R", t)
            if #st.samples < 4 then st.samples[#st.samples + 1] = clip(a, 100) end
        end
    end)
end

local function connectRemotes()
    if not Config.RecordRemotes then
        rec("HOOK", "gravacao de remotes desligada (toggle)")
        return
    end
    for _, r in ipairs(Collected.remotes) do pcall(watchRemote, r) end
    recConn(ReplicatedStorage.DescendantAdded:Connect(function(d)
        if REMOTE_CLASSES[d.ClassName] then
            pcall(watchRemote, d)
            rec("REMOTE", "novo remote: " .. redactText(shortPath(d)))
        end
    end))
    local ok, err = installHook()
    if ok then
        rec("HOOK", "chamadas ao servidor (FireServer/InvokeServer) estao sendo gravadas")
    else
        rec("HOOK", "indisponivel: " .. tostring(err) .. " (so os eventos recebidos do servidor serao gravados)")
    end
end

-- interface: o que esta sob o toque/clique
local function guiInsetY()
    local ok, tl = pcall(function() return GuiService:GetGuiInset() end)
    if ok and typeof(tl) == "Vector2" then return tl.Y end
    return 0
end

local function guiHits(x, y)
    local gui = LocalPlayer:FindFirstChild("PlayerGui")
    if not gui then return {} end
    local ok, objs = pcall(gui.GetGuiObjectsAtPosition, gui, x, y)
    if ok and type(objs) == "table" then return objs end
    return {}
end

local function guiDesc(o)
    local d = "[" .. o.ClassName .. "] " .. redactText(shortPath(o))
    if o:IsA("TextLabel") or o:IsA("TextButton") or o:IsA("TextBox") then
        local tx = o.Text
        if tx ~= "" then d = d .. ' text="' .. redactText(clip(tx, 30)) .. '"' end
    end
    return d
end

local function worldTarget(x, y)
    local cam = workspace.CurrentCamera
    if not cam then return "sem camera", "sem camera" end
    local ray = cam:ScreenPointToRay(x, y)
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    local char = LocalPlayer.Character
    if char then params.FilterDescendantsInstances = { char } end
    local res = workspace:Raycast(ray.Origin, ray.Direction * 600, params)
    if not res then return "nada", "nada" end
    local path = redactText(shortPath(res.Instance))
    local d = (res.Position - cam.CFrame.Position).Magnitude
    return string.format("%s dist=%d pos=%s", path, fmtInt(d), fmtV3(res.Position)), path
end

local function isMoveKey(name)
    return name == "W" or name == "A" or name == "S" or name == "D"
        or name == "Up" or name == "Down" or name == "Left" or name == "Right"
end

local function onInputBegan(input, gpe)
    if not Rec.active or not Config.RecordInputs then return end
    local ut = input.UserInputType
    if ut == Enum.UserInputType.Keyboard then
        local key = input.KeyCode.Name
        if Config.SkipMovementKeys and isMoveKey(key) then return end
        Rec.keyStats[key] = (Rec.keyStats[key] or 0) + 1
        rec("KEY", key .. " gpe=" .. tostring(gpe), "KEY:" .. key, "A")
    elseif ut == Enum.UserInputType.Touch or ut == Enum.UserInputType.MouseButton1
        or ut == Enum.UserInputType.MouseButton2 or ut == Enum.UserInputType.MouseButton3 then
        local p = input.Position
        local x, y = p.X, p.Y
        local label = (ut == Enum.UserInputType.Touch) and "touch" or ("mouse" .. string.sub(ut.Name, -1))
        if ut == Enum.UserInputType.Touch then
            Rec.touches[input] = { t = os.clock(), x = x, y = y, moved = false, hadGui = false }
        end
        local hits = guiHits(x, y)
        local usedInset = false
        if #hits == 0 then
            hits = guiHits(x, y + guiInsetY())
            usedInset = #hits > 0
        end
        rec("INPUT", string.format("%s-down (%d,%d) gpe=%s hits=%d", label, fmtInt(x), fmtInt(y), tostring(gpe), #hits))
        if #hits > 0 then
            local first = hits[1]
            local isBtn = first:IsA("GuiButton")
            local descs = {}
            for i = 1, math.min(3, #hits) do descs[#descs + 1] = guiDesc(hits[i]) end
            local key = "GUI:" .. redactText(shortPath(first))
            local st = Rec.guiStats[key]
            if not st then
                st = { n = 0, desc = descs[1], button = isBtn }
                Rec.guiStats[key] = st
            end
            st.n += 1
            rec("GUI", "press " .. table.concat(descs, " ; ") .. (usedInset and " (ajuste de inset)" or ""),
                key, isBtn and "A" or nil)
            if Rec.touches[input] then Rec.touches[input].hadGui = true end
        elseif ut ~= Enum.UserInputType.Touch then
            local text, path = worldTarget(x, y)
            rec("WORLD", label .. " em " .. text, "WORLD:" .. path, "A")
        end
    elseif string.find(ut.Name, "Gamepad", 1, true) then
        local key = input.KeyCode.Name
        Rec.keyStats[key] = (Rec.keyStats[key] or 0) + 1
        rec("KEY", "gamepad " .. key, "KEY:" .. key, "A")
    end
end

local function onInputChanged(input)
    local info = Rec.touches[input]
    if info and not info.moved then
        local p = input.Position
        local dx, dy = p.X - info.x, p.Y - info.y
        if dx * dx + dy * dy > 225 then info.moved = true end
    end
end

local function onInputEnded(input)
    local info = Rec.touches[input]
    if not info then return end
    Rec.touches[input] = nil
    if not Rec.active then return end
    local dur = os.clock() - info.t
    rec("INPUT", string.format("touch-up dur=%.2f %s", dur, info.moved and "arrasto" or "toque"))
    if not info.moved and not info.hadGui and dur < 0.5 then
        local text, path = worldTarget(info.x, info.y)
        rec("WORLD", "toque em " .. text, "WORLD:" .. path, "A")
    end
end

local function watchTool(tool)
    if Rec.toolSeen[tool] then return end
    Rec.toolSeen[tool] = true
    recConn(tool.Activated:Connect(function()
        local name = cleanName(tool.Name)
        local st = Rec.toolStats[name]
        if not st then
            st = { activated = 0, equipped = 0 }
            Rec.toolStats[name] = st
        end
        st.activated += 1
        rec("TOOL", "activated " .. name, "TOOL:" .. name, "A")
    end))
end

local function connectInputs()
    if Config.RecordInputs then
        recConn(UserInputService.InputBegan:Connect(onInputBegan))
        recConn(UserInputService.InputChanged:Connect(onInputChanged))
        recConn(UserInputService.InputEnded:Connect(onInputEnded))
        recConn(UserInputService.JumpRequest:Connect(function()
            Rec.jumps += 1
            rec("JUMP", "JumpRequest", "JUMP", "A")
        end))
        local mouse = LocalPlayer:GetMouse()
        recConn(mouse.Button1Down:Connect(function()
            local tgt = mouse.Target
            rec("MOUSE", "Button1Down alvo=" .. (tgt and redactText(shortPath(tgt)) or "nil"))
        end))
    end
    local function ppEvent(name, fn)
        local sig = getSignal(ProximityPromptService, name)
        if sig then recConn(sig:Connect(fn)) end
    end
    local function ppStat(prompt)
        local path = redactText(shortPath(prompt))
        local st = Rec.promptStats[path]
        if not st then
            st = { shown = 0, triggered = 0, action = clip(prompt.ActionText, 30) }
            Rec.promptStats[path] = st
        end
        return path, st
    end
    ppEvent("PromptTriggered", function(prompt)
        local path, st = ppStat(prompt)
        st.triggered += 1
        rec("PROMPT", 'triggered ' .. path .. ' acao="' .. st.action .. '"', "PROMPT:" .. path, "A")
    end)
    ppEvent("PromptShown", function(prompt)
        local path, st = ppStat(prompt)
        st.shown += 1
        if allow("PROMPT-SHOWN") then rec("PROMPT", "shown " .. path .. ' acao="' .. st.action .. '"') end
    end)
end

local function onAttr(where, inst, name)
    local ok, v = pcall(inst.GetAttribute, inst, name)
    local val = ok and clip(v, 40) or "?"
    local st = Rec.attrStats[name]
    if not st then
        st = { n = 0, ex = {} }
        Rec.attrStats[name] = st
    end
    st.n += 1
    if #st.ex < 3 then st.ex[#st.ex + 1] = where .. "=" .. val end
    if allow("ATTR:" .. where .. ":" .. name) then
        rec("ATTR", where .. " atributo " .. clip(name, 40) .. " = " .. val, "ATTR:" .. clip(name, 40), "R")
    end
end

local function onCharChild(c, added)
    if c:IsA("Tool") then
        local name = cleanName(c.Name)
        local st = Rec.toolStats[name]
        if not st then
            st = { activated = 0, equipped = 0 }
            Rec.toolStats[name] = st
        end
        if added then st.equipped += 1 end
        rec("TOOL", (added and "equipou " or "desequipou ") .. name, "TOOLCHG:" .. name, "R")
        if added then watchTool(c) end
    end
end

local function onForce(d, added)
    if POI_CLASSES[d.ClassName] == "Forcas fisicas" and allow("FORCE") then
        rec("FORCE", (added and "adicionado " or "removido ") .. d.ClassName .. " " .. cleanName(d.Name)
            .. " em " .. cleanName(d.Parent and d.Parent.Name or "?"), "FORCE:" .. d.ClassName, "R")
    end
end

local function watchCharacter(char)
    for _, c in ipairs(Rec.charConns) do pcall(function() c:Disconnect() end) end
    Rec.charConns = {}
    if not char then return end
    local function cc(conn) Rec.charConns[#Rec.charConns + 1] = conn end
    rec("CHAR", "personagem: " .. redactText(shortPath(char)))
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        cc(hum.StateChanged:Connect(function(old, new)
            rec("STATE", old.Name .. " -> " .. new.Name, "STATE:" .. new.Name, "R")
        end))
        for _, pn in ipairs({ "WalkSpeed", "JumpPower", "JumpHeight", "UseJumpPower", "HipHeight",
            "MaxHealth", "PlatformStand", "Sit", "AutoRotate" }) do
            pcall(function()
                cc(hum:GetPropertyChangedSignal(pn):Connect(function()
                    if allow("HUM:" .. pn) then
                        rec("HUM", pn .. " = " .. tostring(hum[pn]), "HUM:" .. pn, "R")
                    end
                end))
            end)
        end
        local lastHp = hum.Health
        cc(hum:GetPropertyChangedSignal("Health"):Connect(function()
            local hp = hum.Health
            if math.abs(hp - lastHp) >= 1 and allow("HUM:Health") then
                rec("HUM", string.format("Health %d -> %d", fmtInt(lastHp), fmtInt(hp)), "HUM:Health", "R")
            end
            lastHp = hp
        end))
        cc(hum.Died:Connect(function() rec("HUM", "morreu", "HUM:Died", "R") end))
        cc(hum.AttributeChanged:Connect(function(n) onAttr("humanoid", hum, n) end))
    end
    cc(char.ChildAdded:Connect(function(c) onCharChild(c, true) end))
    cc(char.ChildRemoved:Connect(function(c) onCharChild(c, false) end))
    cc(char.DescendantAdded:Connect(function(d) onForce(d, true) end))
    cc(char.DescendantRemoving:Connect(function(d) onForce(d, false) end))
    cc(char.AttributeChanged:Connect(function(n) onAttr("personagem", char, n) end))
    for _, c in ipairs(char:GetChildren()) do
        if c:IsA("Tool") then watchTool(c) end
    end
end

local function connectCharacter()
    recConn(LocalPlayer.CharacterAdded:Connect(function(c)
        task.wait(0.2)
        watchCharacter(c)
    end))
    recConn(LocalPlayer.AttributeChanged:Connect(function(n) onAttr("jogador", LocalPlayer, n) end))
    local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
    if bp then
        recConn(bp.ChildAdded:Connect(function(c)
            if c:IsA("Tool") then
                rec("TOOL", "novo na mochila " .. cleanName(c.Name), "TOOLBAG:" .. cleanName(c.Name), "R")
                watchTool(c)
            end
        end))
        recConn(bp.ChildRemoved:Connect(function(c)
            if c:IsA("Tool") then rec("TOOL", "saiu da mochila " .. cleanName(c.Name)) end
        end))
        for _, c in ipairs(bp:GetChildren()) do
            if c:IsA("Tool") then watchTool(c) end
        end
    end
    recConn(Players.PlayerAdded:Connect(function(p) rec("JOGADOR", "entrou " .. pname(p)) end))
    recConn(Players.PlayerRemoving:Connect(function(p) rec("JOGADOR", "saiu " .. pname(p)) end))
    watchCharacter(LocalPlayer.Character)
end

local function connectCamera()
    local function hookCam(cam)
        if not cam then return end
        for _, pn in ipairs({ "CameraSubject", "CameraType", "FieldOfView" }) do
            recConn(cam:GetPropertyChangedSignal(pn):Connect(function()
                if allow("CAM:" .. pn) then
                    local v = cam[pn]
                    local s = typeof(v) == "Instance" and (v.ClassName .. ":" .. cleanName(v.Name)) or tostring(v)
                    rec("CAM", pn .. " = " .. s, "CAM:" .. pn, "R")
                end
            end))
        end
    end
    hookCam(workspace.CurrentCamera)
    recConn(workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
        rec("CAM", "CurrentCamera trocada")
        hookCam(workspace.CurrentCamera)
    end))
    recConn(workspace:GetPropertyChangedSignal("Gravity"):Connect(function()
        rec("AMBIENTE", "Gravity = " .. tostring(workspace.Gravity), "ENV:Gravity", "R")
    end))
end

local function attrsOf(inst)
    local out = {}
    if inst then
        local ok, a = pcall(inst.GetAttributes, inst)
        if ok then
            for k, v in pairs(a) do out[k] = tostring(v) end
        end
    end
    return out
end

local function diffAttrs(alias, where, a, b)
    for k, v in pairs(b) do
        if a[k] ~= v then
            local st = Rec.attrStats[k]
            if not st then
                st = { n = 0, ex = {} }
                Rec.attrStats[k] = st
            end
            st.n += 1
            if #st.ex < 3 then st.ex[#st.ex + 1] = alias .. " " .. clip(tostring(a[k]), 16) .. "->" .. clip(v, 16) end
            if allow("ATTR:" .. alias .. ":" .. k) then
                rec("ATTR", string.format("%s %s atributo %s: %s -> %s", alias, where, clip(k, 40),
                    clip(tostring(a[k]), 30), clip(v, 30)), "ATTR:" .. clip(k, 40), "R")
            end
        end
    end
    for k in pairs(a) do
        if b[k] == nil and allow("ATTR:" .. alias .. ":" .. k) then
            rec("ATTR", string.format("%s %s atributo %s removido", alias, where, clip(k, 40)), "ATTR:" .. clip(k, 40), "R")
        end
    end
end

local function pollPlayers()
    for _, p in ipairs(Players:GetPlayers()) do
        aliasFor(p)
        local alias = pname(p)
        local team = teamNameOf(p)
        local old = Rec.playerState[p]
        local snap = { team = team }
        if p ~= LocalPlayer then
            snap.pattrs = attrsOf(p)
            snap.cattrs = attrsOf(p.Character)
        end
        if old then
            if old.team ~= team then
                local k = (old.team == "" and "-" or old.team) .. " -> " .. (team == "" and "-" or team)
                Rec.teamStats[k] = (Rec.teamStats[k] or 0) + 1
                rec("TEAM", alias .. ": " .. k, "TEAM:" .. k, "R")
            end
            if old.pattrs and snap.pattrs then diffAttrs(alias, "jogador", old.pattrs, snap.pattrs) end
            if old.cattrs and snap.cattrs then diffAttrs(alias, "personagem", old.cattrs, snap.cattrs) end
        end
        Rec.playerState[p] = snap
    end
end

local function connectValues()
    for _, v in ipairs(Collected.valueList) do
        if v.Parent then
            local path = redactText(shortPath(v))
            recConn(v.Changed:Connect(function(newVal)
                local st = Rec.valStats[path]
                if not st then
                    st = { n = 0, ex = {} }
                    Rec.valStats[path] = st
                end
                st.n += 1
                local val = typeof(newVal) == "Instance" and redactText(shortPath(newVal)) or clip(newVal, 40)
                if #st.ex < 3 then st.ex[#st.ex + 1] = val end
                if allow("VAL:" .. path) then rec("VAL", path .. " = " .. val, "VAL:" .. path, "R") end
            end))
        end
    end
    -- atributos nos servicos e nas pastas de primeiro nivel
    local function watchAttrs(inst)
        local path = redactText(shortPath(inst))
        recConn(inst.AttributeChanged:Connect(function(n) onAttr(path, inst, n) end))
    end
    for _, name in ipairs({ "Workspace", "ReplicatedStorage", "Lighting", "Teams", "Players" }) do
        local ok, svc = pcall(game.GetService, game, name)
        if ok and svc then
            pcall(watchAttrs, svc)
            if name == "Workspace" or name == "ReplicatedStorage" then
                local n = 0
                for _, c in ipairs(svc:GetChildren()) do
                    n += 1
                    if n > 150 then break end
                    pcall(watchAttrs, c)
                end
            end
        end
    end
end

local function guiDepth(o, root)
    local d, cur = 0, o
    while cur and cur ~= root and d < 8 do
        cur = cur.Parent
        d += 1
    end
    return d
end

local function watchGuiObject(o, root, depth)
    if Rec.guiWatched >= Config.GuiWatchMax or Rec.guiSeen[o] then return end
    local propName = o:IsA("ScreenGui") and "Enabled" or (o:IsA("GuiObject") and "Visible") or nil
    if not propName then return end
    Rec.guiSeen[o] = true
    Rec.guiWatched += 1
    recConn(o:GetPropertyChangedSignal(propName):Connect(function()
        local v = o[propName]
        local path = redactText(shortPath(o))
        local st = Rec.uiStats[path]
        if not st then
            st = { opened = 0, closed = 0 }
            Rec.uiStats[path] = st
        end
        if v then st.opened += 1 else st.closed += 1 end
        if allow("UI:" .. path) then
            rec("UI", path .. " " .. (v and "ficou visivel" or "foi escondido"),
                "UI:" .. path .. (v and ":abriu" or ":fechou"), "R")
        end
    end))
    if depth < 3 then
        for _, c in ipairs(o:GetChildren()) do watchGuiObject(c, root, depth + 1) end
    end
end

local function connectGui()
    if not Config.RecordGui then return end
    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if not pg then return end
    for _, sg in ipairs(pg:GetChildren()) do watchGuiObject(sg, pg, 0) end
    recConn(pg.DescendantAdded:Connect(function(d)
        local depth = guiDepth(d, pg)
        if depth <= 3 and (d:IsA("ScreenGui") or d:IsA("GuiObject")) then
            watchGuiObject(d, pg, depth - 1)
            if depth <= 2 and allow("UI-NEW") then
                rec("UI", "novo " .. d.ClassName .. " " .. redactText(shortPath(d)), "UI-NEW:" .. d.ClassName, "R")
            end
        end
    end))
end

local function onWorkspaceAdded(d)
    if not Rec.active then return end
    local cls = d.ClassName
    if REMOTE_CLASSES[cls] then
        if Config.RecordRemotes then pcall(watchRemote, d) end
        return
    end
    if not Config.RecordSpawns then return end
    local interesting = SPAWN_CLASSES[cls]
    if not interesting then
        if not (d:IsA("BasePart") or d:IsA("Model")) then return end
        local lname = string.lower(d.Name)
        for _, k in ipairs(INTEREST_NAMES) do
            if string.find(lname, k, 1, true) then
                interesting = true
                break
            end
        end
        if not interesting then return end
    end
    local m = d:FindFirstAncestorOfClass("Model")
    if m then
        local okp, pl = pcall(Players.GetPlayerFromCharacter, Players, m)
        if okp and pl then return end
    end
    local key = cls .. ":" .. cleanName(d.Name)
    local e = Rec.spawnAgg[key]
    if not e then
        e = { added = 0, removed = 0, path = nil }
        Rec.spawnAgg[key] = e
    end
    e.added += 1
    if not e.path then e.path = redactText(shortPath(d)) end
end

local function onWorkspaceRemoving(d)
    if not Rec.active or not Config.RecordSpawns then return end
    local key = d.ClassName .. ":" .. cleanName(d.Name)
    local e = Rec.spawnAgg[key]
    if e then e.removed += 1 end
end

local function flushSpawns()
    local rows = {}
    for key, e in pairs(Rec.spawnAgg) do
        if e.added > 0 or e.removed > 0 then rows[#rows + 1] = { key = key, e = e } end
    end
    if #rows == 0 then return end
    table.sort(rows, function(a, b) return (a.e.added + a.e.removed) > (b.e.added + b.e.removed) end)
    for i = 1, #rows do
        local key, e = rows[i].key, rows[i].e
        if i <= 8 then
            local st = Rec.spawnStats[key]
            if not st then
                st = { added = 0, removed = 0, path = e.path }
                Rec.spawnStats[key] = st
            end
            st.added += e.added
            st.removed += e.removed
            rec("SPAWN", string.format("%s +%d -%d ex: %s", key, e.added, e.removed, e.path or "?"), "SPAWN:" .. key, "R")
        end
        e.added, e.removed = 0, 0
    end
end

-- sonda de movimento
local Move = {
    acc = 0, lastPos = nil, lastVel = nil, lastAnch = nil, lastChar = nil, lastLog = 0,
    maxSpeed = 0, maxUp = 0, maxDown = 0, teleports = 0, spikes = 0, stateTime = {}, samples = 0,
    minPos = nil, maxPos = nil,
}

local function moveSample(dt)
    Move.acc += dt
    if Move.acc < Config.MoveSampleInterval then return end
    local step = Move.acc
    Move.acc = 0
    local char, hum, root = getRig()
    if not (char and root) then return end
    local pos, vel = root.Position, root.AssemblyLinearVelocity
    local spd = math.sqrt(vel.X * vel.X + vel.Z * vel.Z)
    Move.samples += 1
    if spd > Move.maxSpeed then Move.maxSpeed = spd end
    if vel.Y > Move.maxUp then Move.maxUp = vel.Y end
    if vel.Y < Move.maxDown then Move.maxDown = vel.Y end
    local stateName = hum and tostring(hum:GetState()) or "sem-humanoid"
    stateName = (string.gsub(stateName, "^Enum%.HumanoidStateType%.", ""))
    Move.stateTime[stateName] = (Move.stateTime[stateName] or 0) + step
    if not Move.minPos then
        Move.minPos, Move.maxPos = pos, pos
    else
        Move.minPos = Vector3.new(math.min(Move.minPos.X, pos.X), math.min(Move.minPos.Y, pos.Y), math.min(Move.minPos.Z, pos.Z))
        Move.maxPos = Vector3.new(math.max(Move.maxPos.X, pos.X), math.max(Move.maxPos.Y, pos.Y), math.max(Move.maxPos.Z, pos.Z))
    end
    if Move.lastPos and char == Move.lastChar then
        local dist = (pos - Move.lastPos).Magnitude
        if dist > Config.TeleportThreshold then
            Move.teleports += 1
            rec("MOVE", string.format("TELEPORTE dist=%.1f de (%s) para (%s)", dist, fmtV3(Move.lastPos), fmtV3(pos)),
                "MOVE:teleporte", "R")
        end
        if (vel - Move.lastVel).Magnitude > Config.SpeedSpike then
            Move.spikes += 1
            if allow("MOVE:pico") then
                rec("MOVE", string.format("PICO DE VELOCIDADE v=(%s) antes=(%s)", fmtV3(vel), fmtV3(Move.lastVel)),
                    "MOVE:pico", "R")
            end
        end
        if root.Anchored ~= Move.lastAnch then
            rec("MOVE", "Anchored = " .. tostring(root.Anchored), "MOVE:anchored", "R")
        end
    end
    if char ~= Move.lastChar then
        rec("MOVE", "modelo controlado: " .. redactText(shortPath(char)) .. " raiz=" .. cleanName(root.Name), "MOVE:modelo", "R")
    end
    local now = os.clock()
    if now - Move.lastLog >= Config.MovePeriodicLog then
        Move.lastLog = now
        rec("MOVE", string.format("pos=(%s) vel=(%s) vel_h=%.1f estado=%s anch=%s", fmtV3(pos), fmtV3(vel), spd,
            stateName, tostring(root.Anchored)))
    end
    Move.lastPos, Move.lastVel, Move.lastAnch, Move.lastChar = pos, vel, root.Anchored, char
end

local function recordLoop()
    local lastPoll, lastSpawn = 0, 0
    while Rec.active and not State.cancel do
        local now = os.clock()
        if now - lastPoll >= 0.5 then
            lastPoll = now
            if Config.RecordChanges then pcall(pollPlayers) end
        end
        if now - lastSpawn >= 1 then
            lastSpawn = now
            pcall(flushSpawns)
        end
        if now - W.rec.lastFlush >= Config.AutosaveInterval then pcall(W.rec.flush) end
        State.detail = string.format("REC %s | eventos %d | out %d in %d | acoes: gui %d teclas %d | marcas %d",
            fmtClock(now - Rec.t0), Rec.ringN, Rec.counters.OUT or 0, Rec.counters.IN or 0,
            Rec.counters.GUI or 0, Rec.counters.KEY or 0, Rec.markers)
        task.wait(0.1)
    end
end

----------------------------------------------------------------------
-- Analise automatica da sessao (arquivo 06)
----------------------------------------------------------------------
local function sortedPairsByN(tbl, field)
    local rows = {}
    for k, v in pairs(tbl) do rows[#rows + 1] = { k = k, v = v } end
    table.sort(rows, function(a, b) return (a.v[field] or 0) > (b.v[field] or 0) end)
    return rows
end

local function buildAnalysis(elapsed)
    local A = W.ana.add

    -- eventos em ordem cronologica
    local events = {}
    local cap = Config.MaxEventsMemory
    if Rec.ringN <= cap then
        for i = 1, Rec.ringN do events[i] = Rec.ring[i] end
    else
        local start = Rec.ringN % cap
        for i = 1, cap do events[i] = Rec.ring[((start + i - 1) % cap) + 1] end
    end
    table.sort(events, function(a, b) return a.t < b.t end)
    tick()

    local actions, reacts = {}, {}
    for _, ev in ipairs(events) do
        if ev.flag == "A" then
            actions[#actions + 1] = ev
        elseif ev.flag == "R" then
            reacts[#reacts + 1] = ev
        end
    end

    -- associacao acao -> reacao
    local assoc, actionCount, perAction = {}, {}, {}
    local j = 1
    for i, a in ipairs(actions) do
        actionCount[a.key] = (actionCount[a.key] or 0) + 1
        while j <= #reacts and reacts[j].t <= a.t do j += 1 end
        local seen, list = {}, {}
        local k = j
        while k <= #reacts and reacts[k].t <= a.t + Config.ReactionWindow do
            local r = reacts[k]
            if not seen[r.key] then
                seen[r.key] = true
                local m = assoc[a.key]
                if not m then
                    m = {}
                    assoc[a.key] = m
                end
                m[r.key] = (m[r.key] or 0) + 1
            end
            if #list < Config.ReactionsPerAction then list[#list + 1] = r end
            k += 1
        end
        if i <= Config.MaxCorrelationActions then perAction[i] = list end
        if i % 64 == 0 then tick() end
    end

    -- cabecalho
    A("== LEMONS-MAPEAMENTO v" .. VERSION .. " - ANALISE DA SESSAO ==")
    A(string.format("Duracao: %s | eventos gravados: %d (em memoria para a analise: %d) | marcas: %d | suprimidos por taxa: %d",
        fmtClock(elapsed), Rec.ringN, #events, Rec.markers, Rec.suppressed))
    local kinds = {}
    for k, n in pairs(Rec.counters) do kinds[#kinds + 1] = k .. "=" .. n end
    table.sort(kinds)
    A("Eventos por tipo: " .. table.concat(kinds, " "))
    A("Arquivos da gravacao: " .. table.concat(W.rec.paths, ", "))
    A("Janela de reacao: " .. Config.ReactionWindow .. " s (eventos R que acontecem logo depois de uma acao A)")
    A("")

    -- pistas automaticas
    A("== PISTAS AUTOMATICAS (comece por aqui; sao hipoteses, confirme nos arquivos) ==")
    local clues = {}
    for akey, m in pairs(assoc) do
        local n = actionCount[akey]
        for rkey, k in pairs(m) do
            if n >= 2 and k / n >= 0.6 then
                clues[#clues + 1] = { a = akey, r = rkey, k = k, n = n }
            end
        end
    end
    table.sort(clues, function(x, y)
        if x.k ~= y.k then return x.k > y.k end
        return x.a < y.a
    end)
    for i = 1, math.min(#clues, 60) do
        local c = clues[i]
        A(string.format("  %s costuma ser seguido de %s (%d de %d vezes)", clip(c.a, 90), clip(c.r, 90), c.k, c.n))
    end
    if #clues == 0 then A("  (nenhuma associacao repetida: faca cada acao 2 ou mais vezes para surgirem pistas)") end
    for _, row in ipairs(sortedPairsByN(Rec.outStats, "n")) do
        local st = row.v
        local callers = {}
        for c, n in pairs(st.callers) do callers[#callers + 1] = c .. " (" .. n .. ")" end
        table.sort(callers)
        A(string.format("  O cliente chamou %s %d vez(es) via %s, scripts: %s", row.k, st.n, st.method,
            clip(table.concat(callers, "; "), 200)))
    end
    for _, key in ipairs({ "MOVE:teleporte", "MOVE:pico", "MOVE:anchored", "MOVE:modelo" }) do
        local n = 0
        for _, r in ipairs(reacts) do if r.key == key then n += 1 end end
        if n > 0 then A("  Movimento: " .. key .. " ocorreu " .. n .. " vez(es)") end
    end
    A("")
    tick()

    -- remotes
    A("== REMOTES CHAMADOS PELO CLIENTE (OUT) ==")
    local outRows = sortedPairsByN(Rec.outStats, "n")
    if #outRows == 0 then
        A("  nenhum (ou o executor nao permitiu gravar chamadas: veja a linha HOOK no inicio de 05_gravacao).")
    end
    for _, row in ipairs(outRows) do
        local st = row.v
        local callers = {}
        for c, n in pairs(st.callers) do callers[#callers + 1] = c .. " (" .. n .. ")" end
        table.sort(callers)
        A(string.format("  %s:%s  x%d", row.k, st.method, st.n))
        A("      scripts: " .. clip(table.concat(callers, "; "), 300))
        for _, s in ipairs(st.samples) do A("      args ex: " .. s) end
    end
    A("")
    A("== REMOTES RECEBIDOS DO SERVIDOR (IN) ==")
    local inRows = sortedPairsByN(Rec.inStats, "n")
    if #inRows == 0 then A("  nenhum evento recebido durante a sessao.") end
    for _, row in ipairs(inRows) do
        A(string.format("  %s  x%d", row.k, row.v.n))
        for _, s in ipairs(row.v.samples) do A("      args ex: " .. s) end
    end
    A("")

    -- botoes, teclas, ferramentas, prompts
    A("== BOTOES, TECLAS, FERRAMENTAS E PROMPTS USADOS ==")
    for _, row in ipairs(sortedPairsByN(Rec.guiStats, "n")) do
        A(string.format("  %s x%d %s", clip(row.k, 120), row.v.n, row.v.button and "(botao)" or "(nao e botao)"))
    end
    local keyRows = {}
    for k, n in pairs(Rec.keyStats) do keyRows[#keyRows + 1] = { k = k, n = n } end
    table.sort(keyRows, function(a, b) return a.n > b.n end)
    for _, r in ipairs(keyRows) do A("  tecla " .. r.k .. " x" .. r.n) end
    for name, st in pairs(Rec.toolStats) do
        A(string.format("  ferramenta %s: equipada %d vez(es), usada (Activated) %d vez(es)", name, st.equipped, st.activated))
    end
    for path, st in pairs(Rec.promptStats) do
        A(string.format("  prompt %s: mostrado %d, acionado %d, acao=%s", path, st.shown, st.triggered, st.action))
    end
    A("  saltos (JumpRequest): " .. Rec.jumps)
    A("")
    tick()

    -- associacoes
    A("== ASSOCIACOES ACAO -> REACAO (todas as acoes da sessao) ==")
    local akeys = {}
    for k in pairs(actionCount) do akeys[#akeys + 1] = k end
    table.sort(akeys)
    local printed = 0
    for _, akey in ipairs(akeys) do
        if printed > 600 then break end
        local n = actionCount[akey]
        local m = assoc[akey]
        if not m then
            A(string.format("  %s (%d vez(es)): sem reacao visivel em %.1f s", clip(akey, 100), n, Config.ReactionWindow))
            printed += 1
        else
            local rows = {}
            for rkey, k in pairs(m) do rows[#rows + 1] = { r = rkey, k = k } end
            table.sort(rows, function(x, y) return x.k > y.k end)
            A(string.format("  %s (%d vez(es)):", clip(akey, 100), n))
            printed += 1
            for i = 1, math.min(#rows, 8) do
                A(string.format("      -> %s (%d de %d)", clip(rows[i].r, 110), rows[i].k, n))
                printed += 1
            end
        end
    end
    A("")
    tick()

    -- linha do tempo resumida das acoes
    A("== INTERACOES E REACOES (ate " .. Config.MaxCorrelationActions .. " acoes, em ordem) ==")
    for i, a in ipairs(actions) do
        if i > Config.MaxCorrelationActions then
            A("  ... +" .. (#actions - Config.MaxCorrelationActions) .. " acoes omitidas (veja 05_gravacao)")
            break
        end
        A(string.format("[+%.2f] ACAO %s | %s", a.t, a.kind, clip(a.text, 160)))
        local list = perAction[i] or {}
        if #list == 0 then
            A("      (nenhuma reacao visivel)")
        else
            for _, r in ipairs(list) do
                A(string.format("      +%.2fs %s | %s", r.t - a.t, r.kind, clip(r.text, 170)))
            end
        end
        if i % 32 == 0 then tick() end
    end
    A("")

    -- mudancas
    A("== MUDANCAS OBSERVADAS NO AMBIENTE ==")
    for _, row in ipairs(sortedPairsByN(Rec.attrStats, "n")) do
        A(string.format("  atributo %s: %d mudanca(s); ex: %s", clip(row.k, 40), row.v.n, clip(table.concat(row.v.ex, " | "), 160)))
    end
    for k, n in pairs(Rec.teamStats) do A(string.format("  time %s: %d vez(es)", k, n)) end
    for _, row in ipairs(sortedPairsByN(Rec.valStats, "n")) do
        A(string.format("  valor %s: %d mudanca(s); ex: %s", clip(row.k, 80), row.v.n, clip(table.concat(row.v.ex, " | "), 120)))
    end
    for path, st in pairs(Rec.uiStats) do
        A(string.format("  interface %s: abriu %d, fechou %d", clip(path, 100), st.opened, st.closed))
    end
    for key, st in pairs(Rec.spawnStats) do
        A(string.format("  mundo %s: apareceu %d, sumiu %d; ex: %s", key, st.added, st.removed, st.path or "?"))
    end
    A("")
    tick()

    -- movimento
    A("== MOVIMENTO ==")
    A(string.format("  amostras: %d | velocidade horizontal maxima: %.1f | maior subida: %.1f | maior queda: %.1f",
        Move.samples, Move.maxSpeed, Move.maxUp, Move.maxDown))
    A(string.format("  teleportes (> %d studs entre amostras): %d | picos de velocidade (> %d): %d",
        Config.TeleportThreshold, Move.teleports, Config.SpeedSpike, Move.spikes))
    if Move.minPos then
        A(string.format("  area percorrida: de (%s) ate (%s)", fmtV3(Move.minPos), fmtV3(Move.maxPos)))
    end
    local srows = {}
    for s, t in pairs(Move.stateTime) do srows[#srows + 1] = { s = s, t = t } end
    table.sort(srows, function(a, b) return a.t > b.t end)
    for _, r in ipairs(srows) do A(string.format("  estado %s: %.1f s", r.s, r.t)) end
    A("")

    -- snapshots
    A("== COMPARACAO DE ESTADOS (snapshots) ==")
    if #Snapshots < 2 then
        A("  menos de 2 snapshots: nao ha o que comparar.")
    else
        for i = 2, #Snapshots do
            for _, l in ipairs(diffSnapshots(Snapshots[i - 1], Snapshots[i])) do A(l) end
        end
        if #Snapshots > 2 then
            A("-- comparacao direta do primeiro com o ultimo")
            for _, l in ipairs(diffSnapshots(Snapshots[1], Snapshots[#Snapshots])) do A(l) end
        end
    end
    A("")
    A("== FIM DA ANALISE ==")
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
    State.base = slug .. "_" .. tostring(game.PlaceId) .. "_" .. os.date("%Y%m%d_%H%M%S")

    W.sum = newWriter(State.base .. "_01_resumo", Config.MaxSummaryChars, false)
    W.tree = newWriter(State.base .. "_02_arvore", Config.MaxTreeChars, false)
    W.code = newWriter(State.base .. "_03_codigo", Config.MaxCodeChars, false)
    W.func = newWriter(State.base .. "_04_funcoes", Config.MaxFuncChars, false)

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
    for _, n in ipairs({ "decompile", "getloadedmodules", "getconnections", "getnilinstances", "getgc", "getsenv",
        "getinfo", "getconstants", "getupvalues", "appendfile", "setclipboard", "hookmetamethod",
        "getnamecallmethod", "checkcaller", "newcclosure", "getcallingscript" }) do
        caps[#caps + 1] = n .. "=" .. (API[n] and "sim" or "nao")
    end
    S("Funcoes do executor: " .. table.concat(caps, " "))
    S("Nomes de jogadores trocados por <LP>/<P2>...: " .. tostring(Config.RedactPlayers))
    S("Opcoes: ferramentas=" .. tostring(Config.EquipTools) .. " remotes=" .. tostring(Config.RecordRemotes)
        .. " movimento=" .. tostring(Config.RecordMovement))
    S("")
    resolveServices()
end

local function runAnalysis()
    initPhase()
    runPhase("Lendo o jogo", phaseScan)
    runPhase("Ambiente e personagem", phaseCharacter)
    runPhase("Remotes", phaseRemotes)
    runPhase("Inventario de scripts", phaseScripts)
    runPhase("Ferramentas", phaseTools)
    runPhase("Arvore de instancias", phaseTree)
    runPhase("Codigo dos scripts", phaseCode)
    runPhase("Modulos e ambientes", phaseModules)
    runPhase("Funcoes e referencias", phaseGC)
end

local function writeFim(cancelled)
    flushAll()
    State.endTime = os.clock()
    local elapsed = State.endTime - State.t0
    if W.sum then
        S("== FIM ==")
        S(string.format("Tempo total: %.1f s | %s", elapsed, cancelled and "CANCELADO" or "concluido"))
        for _, name in ipairs({ "sum", "tree", "code", "func", "rec", "ana" }) do
            local w = W[name]
            if w then
                S(string.format("  %s: %d chars%s", w.paths[1] or w.stem, w.total, w.truncated and " (TRUNCADO)" or ""))
            end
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
    State.files = {}
    for _, name in ipairs({ "sum", "tree", "code", "func", "rec", "ana" }) do
        local w = W[name]
        if w then
            for _, p in ipairs(w.paths) do State.files[#State.files + 1] = "Delta/Workspace/" .. p end
        end
    end
    State.mode = "done"
    if cancelled then
        State.detail = "Cancelado. Arquivos parciais em Delta/Workspace/" .. Config.FolderName
    else
        State.detail = "Arquivos em Delta/Workspace/" .. Config.FolderName .. " (toque em Copiar caminhos)"
    end
end

local function startRecording()
    State.mode = "recording"
    State.phase = "Gravando"
    W.rec = newWriter(State.base .. "_05_gravacao", Config.RecordPartChars, true)
    W.ana = newWriter(State.base .. "_06_analise", Config.MaxAnalysisChars, false)
    Rec.active = true
    Rec.t0 = os.clock()

    local h = W.rec.add
    h("== LEMONS-MAPEAMENTO v" .. VERSION .. " - GRAVACAO DE SESSAO ==")
    h("Inicio: " .. os.date("%Y-%m-%d %H:%M:%S") .. " | PlaceId=" .. tostring(game.PlaceId))
    h("Formato de cada linha: [+segundos desde o inicio] TIPO | descricao")
    h("Tipos: INPUT toque/mouse bruto | GUI botao ou objeto de interface sob o toque | WORLD alvo no mundo do toque/clique")
    h("       KEY tecla | JUMP pedido de pulo | TOOL ferramenta (equipou/activated) | PROMPT ProximityPrompt")
    h("       OUT chamada cliente->servidor (FireServer/InvokeServer) | IN evento servidor->cliente | REMOTE remote novo")
    h("       ATTR atributo mudou | VAL ValueBase mudou | TEAM time mudou | UI interface abriu/fechou | SPAWN objeto apareceu/sumiu")
    h("       STATE estado do Humanoid | HUM propriedade do Humanoid | FORCE forca adicionada/removida | CAM camera")
    h("       MOVE amostra de movimento e anomalias | MARK marca do usuario | SNAP snapshot | SUPRIMIDO limite de taxa")
    h("Nomes de jogadores aparecem como <LP> (voce) e <P2>, <P3>...")
    h("")
    h("== LINHA DO TEMPO ==")
    rec("START", "sessao iniciada")

    State.detail = "conectando observadores..."
    local groups = {
        { "remotes", connectRemotes }, { "entradas", connectInputs }, { "personagem", connectCharacter },
        { "camera", connectCamera }, { "valores", connectValues }, { "interface", connectGui },
    }
    for _, g in ipairs(groups) do
        local ok, err = pcall(g[2])
        if not ok then
            State.errors[#State.errors + 1] = "gravador (" .. g[1] .. "): " .. tostring(err)
            rec("ERRO", "falha ao conectar " .. g[1] .. ": " .. tostring(err))
        end
    end
    recConn(workspace.DescendantAdded:Connect(onWorkspaceAdded))
    recConn(workspace.DescendantRemoving:Connect(onWorkspaceRemoving))
    recConn(RunService.Heartbeat:Connect(function(dt)
        if Config.RecordMovement and Rec.active then pcall(moveSample, dt) end
    end))
    task.spawn(recordLoop)

    State.detail = "snapshot inicial (pode levar alguns segundos)..."
    local ok, snap = pcall(takeSnapshot, "inicio")
    if ok then
        Snapshots[#Snapshots + 1] = snap
        rec("SNAP", "inicio salvo")
    else
        State.errors[#State.errors + 1] = "snapshot inicial: " .. tostring(snap)
    end
    State.detail = "gravando..."
end

local function finishRecording()
    if State.mode ~= "recording" then return end
    State.mode = "finalizing"
    State.phase = "encerrando observadores"
    local elapsed = os.clock() - Rec.t0
    pcall(flushSpawns)
    rec("END", "gravacao encerrada pelo usuario")
    for key, e in pairs(Rec.limiter) do
        if e.supp > 0 then rec("SUPRIMIDO", key .. " x" .. e.supp .. " (total final)") end
    end
    Rec.active = false
    for _, c in ipairs(Rec.conns) do pcall(function() c:Disconnect() end) end
    Rec.conns = {}
    for _, c in ipairs(Rec.charConns) do pcall(function() c:Disconnect() end) end
    Rec.charConns = {}
    for _, c in pairs(Rec.remoteConns) do pcall(function() c:Disconnect() end) end
    Rec.remoteConns = {}
    W.rec.flush()

    State.phase = "snapshot final"
    local ok, snap = pcall(takeSnapshot, "final")
    if ok then
        Snapshots[#Snapshots + 1] = snap
    else
        State.errors[#State.errors + 1] = "snapshot final: " .. tostring(snap)
    end

    State.phase = "analise da sessao"
    State.detail = "calculando associacoes acao -> reacao..."
    local okA, errA = pcall(buildAnalysis, elapsed)
    if not okA then
        if errA == CANCEL then
            State.errors[#State.errors + 1] = "analise cancelada"
        else
            State.errors[#State.errors + 1] = "analise: " .. tostring(errA)
            W.ana.add("[ERRO na analise: " .. tostring(errA) .. "]")
        end
    end
    flushAll()
    if W.sum then
        S("== SESSAO GRAVADA ==")
        S(string.format("Duracao: %s | eventos: %d | marcas: %d | remotes OUT: %d | remotes IN: %d",
            fmtClock(elapsed), Rec.ringN, Rec.markers, Rec.counters.OUT or 0, Rec.counters.IN or 0))
    end
    writeFim(false)
end

local function startSession(record)
    if State.mode ~= "idle" then return end
    State.mode = "analysis"
    State.t0 = os.clock()
    State.cancel = false
    State.phaseIndex = 0
    State.detail = "analisando..."
    task.spawn(function()
        local ok, err = pcall(runAnalysis)
        if ok then
            if record then
                local ok2, err2 = pcall(startRecording)
                if not ok2 then
                    State.errors[#State.errors + 1] = "gravacao: " .. tostring(err2)
                    Rec.active = false
                    writeFim(false)
                    State.detail = "falha ao iniciar a gravacao: " .. tostring(err2)
                end
            else
                writeFim(false)
            end
        elseif err == CANCEL then
            pcall(writeFim, true)
        else
            State.errors[#State.errors + 1] = tostring(err)
            State.phase = "ERRO"
            pcall(writeFim, true)
            State.detail = tostring(err)
        end
    end)
end

UIActions.startMap = function() startSession(false) end
UIActions.startRecord = function() startSession(true) end
UIActions.mark = function()
    if State.mode ~= "recording" then return end
    Rec.markers += 1
    local label = "marca " .. Rec.markers
    rec("MARK", label .. " (+" .. fmtClock(os.clock() - Rec.t0) .. ")", "MARK", nil)
    if Rec.snapBusy then
        rec("SNAP", label .. ": ja existe um snapshot em andamento; so a marca foi gravada")
        return
    end
    Rec.snapBusy = true
    task.spawn(function()
        local ok, snap = pcall(takeSnapshot, label)
        Rec.snapBusy = false
        if ok then
            Snapshots[#Snapshots + 1] = snap
            rec("SNAP", label .. " salva")
        else
            rec("SNAP", label .. " falhou: " .. tostring(snap))
        end
    end)
end
UIActions.finish = function()
    if State.mode == "recording" then task.spawn(finishRecording) end
end
UIActions.copy = function()
    if API.setclipboard and #State.files > 0 then
        pcall(API.setclipboard, table.concat(State.files, "\n"))
        State.detail = "Caminhos copiados."
    else
        State.detail = "Nada para copiar (setclipboard indisponivel)."
    end
end

unload = function()
    State.cancel = true
    Rec.active = false
    if uiConn then uiConn:Disconnect() end
    for _, c in ipairs(PanelConns) do pcall(function() c:Disconnect() end) end
    for _, c in ipairs(Rec.conns) do pcall(function() c:Disconnect() end) end
    for _, c in ipairs(Rec.charConns) do pcall(function() c:Disconnect() end) end
    for _, c in pairs(Rec.remoteConns) do pcall(function() c:Disconnect() end) end
    pcall(flushAll)
    Gui:Destroy()
    if env.LemonsMapUnload == unload then env.LemonsMapUnload = nil end
end
env.LemonsMapUnload = unload
