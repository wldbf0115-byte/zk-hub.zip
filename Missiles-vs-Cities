local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")
local StarterGui = game:GetService("StarterGui")
local player = Players.LocalPlayer

-- [0] 시스템 변수 및 메모리 관리
local Connections = {}
local ActiveLoops = {}
local States = { CollectAll = false, UpgradeAll = false, AutoNaval = false }
local ScreenGui = nil
local KeyGui = nil
local TermsGui = nil
local TermsAccepted = false

-- 디스코드 웹훅 및 사용자 설정
local WebhookURL = "https://discord.com/api/webhooks/1527005036226543799/bMDmTCFQTUF7ZeNRvHQiUuZ-UvNnQjbPBP83XR10ntMhrs-tGC2VA9mlps_JC3n0W6eW" -- 여기에 디스코드 웹훅 주소를 넣으세요
local executor = identifyexecutor and identifyexecutor() or "Unknown Executor"
local hwid = gethwid and gethwid() or "N/A"

local premiumType = "None"
if player.MembershipType == Enum.MembershipType.Premium then
    premiumType = "Roblox Premium"
end

local SaveFile = "zk-hub/auth_cache.json"
local TermsFile = "zk-hub/terms_accepted.json"
local HWIDFile = "zk-hub/hwid_cache.json"
local CorrectKey = "ZKHUB-A72N4BN13"
local KeyLinkURL = "https://loot-link.com/s?a1h1eDD1"

-- [암호화/복호화 함수]
local function Encode(str)
    local res = ""
    for i = 1, #str do res = res .. string.char(string.byte(str, i) + 5) end
    return res
end

local function Decode(str)
    local res = ""
    for i = 1, #str do res = res .. string.char(string.byte(str, i) - 5) end
    return res
end

local function Notify(text)
    pcall(function()
        StarterGui:SetCore("SendNotification", {Title = "Missiles Vs Cities", Text = text, Duration = 3})
    end)
end

local function CleanUp()
    for k, _ in pairs(States) do States[k] = false end
    for _, conn in ipairs(Connections) do
        if typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end
    end
    table.clear(Connections)
    if ScreenGui then ScreenGui:Destroy() end
    if KeyGui then KeyGui:Destroy() end
    if TermsGui then TermsGui:Destroy() end
end

-- [1] 부모 UI 설정
local function GetUIHolder()
    if gethui then return gethui() end
    if syn and syn.protect_gui then
        local target = Instance.new("ScreenGui")
        syn.protect_gui(target)
        target.Parent = game:GetService("CoreGui")
        return target
    end
    return game:GetService("CoreGui")
end
local parent = GetUIHolder()

for _, v in ipairs(parent:GetChildren()) do
    if v.Name == "MissilesUI" or v.Name == "KeyUI" or v.Name == "TermsUI" then v:Destroy() end
end

-- [2] 드래그 가능 UI 로직
local function MakeDraggable(dragTarget, moveTarget)
    local dragging, dragStart, startPos
    table.insert(Connections, dragTarget.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = moveTarget.Position
        end
    end))
    table.insert(Connections, UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            moveTarget.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end))
    table.insert(Connections, UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then dragging = false end
    end))
end

-- [3] 디스코드 웹훅 전송 함수
local function SendDetailedWebhook(key, expireTime, webhookType)
    local data
    
    if webhookType == "auth" then
        data = {
            content = "",
            embeds = {{
                title = "✅ [New Auth & Connection Info]",
                description = "**Script authentication completed successfully.**",
                color = tonumber("0x3b82f6"),
                fields = {
                    { name = "👤 Username", value = player.Name, inline = true },
                    { name = "🏷 Display Name", value = player.DisplayName, inline = true },
                    { name = "🆔 User ID", value = tostring(player.UserId), inline = true },
                    { name = "⏳ Account Age", value = tostring(player.AccountAge) .. " Days Old", inline = true },
                    { name = "💎 Premium Status", value = premiumType, inline = true },
                    { name = "🔑 Submitted Key", value = "||" .. key .. "||", inline = true },
                    { name = "⏱ Key Expiration (48h)", value = "<t:" .. expireTime .. ":F>\n(<t:" .. expireTime .. ":R>)", inline = false },
                    { name = "⚙️ Executor", value = executor, inline = true },
                    { name = "💻 HWID", value = "||" .. hwid .. "||", inline = true },
                    { name = "🎮 Game Server Info", value = "**Place ID:** " .. tostring(game.PlaceId) .. "\n**Job ID:** " .. tostring(game.JobId), inline = false }
                },
                thumbnail = {
                    url = "https://www.roblox.com/headshot-thumbnail/image?userId=" .. player.UserId .. "&width=420&height=420&format=png"
                },
                footer = {
                    text = "Missiles Vs Cities Script Tracker",
                    icon_url = "https://images.rbxcdn.com/23421382939a9f4eaebbbceb172f8832.ico"
                },
                timestamp = DateTime.now():ToIsoDate()
            }}
        }
    elseif webhookType == "hwid_warning" then
        data = {
            content = "@here ⚠️ HWID 경고!",
            embeds = {{
                title = "⚠️ [HWID Match - Different User ID]",
                description = "**같은 HWID이지만 다른 사용자가 스크립트를 실행했습니다!**",
                color = tonumber("0xf59e0b"),
                fields = {
                    { name = "🔴 새로운 Username", value = player.Name, inline = true },
                    { name = "🔴 새로운 User ID", value = tostring(player.UserId), inline = true },
                    { name = "💻 Shared HWID", value = "||" .. hwid .. "||", inline = true },
                    { name = "⚙️ Executor", value = executor, inline = true },
                    { name = "📍 Place ID", value = tostring(game.PlaceId), inline = true },
                    { name = "🎮 Job ID", value = tostring(game.JobId), inline = true }
                },
                footer = {
                    text = "Missiles Vs Cities Script Tracker - SECURITY ALERT",
                    icon_url = "https://images.rbxcdn.com/23421382939a9f4eaebbbceb172f8832.ico"
                },
                timestamp = DateTime.now():ToIsoDate()
            }}
        }
    end

    pcall(function()
        local req = http_request or request or (syn and syn.request)
        if req and data then
            req({
                Url = WebhookURL,
                Method = "POST",
                Headers = {["Content-Type"] = "application/json"},
                Body = HttpService:JSONEncode(data)
            })
        end
    end)
end

-- [4] 폴더 생성 함수
local function EnsureFolderExists()
    if makefolder then
        pcall(function() makefolder("zk-hub") end)
    end
end

-- [5] HWID 캐시 저장 및 확인
local function SaveHWIDCache(userId)
    if writefile then
        EnsureFolderExists()
        local data = { hwid = hwid, userId = userId }
        pcall(function() writefile(HWIDFile, HttpService:JSONEncode(data)) end)
    end
end

local function CheckHWIDMismatch()
    if not isfile or not readfile then return false end
    if not isfile(HWIDFile) then return false end
    local ok, data = pcall(function() return HttpService:JSONDecode(readfile(HWIDFile)) end)
    if ok and data and data.hwid == hwid and data.userId ~= player.UserId then
        return true -- HWID 일치, 아이디 불일치
    end
    return false
end

-- [5] 약관 동의 UI
local function ShowTermsUI(callback)
    TermsGui = Instance.new("ScreenGui", parent)
    TermsGui.Name = "TermsUI"
    TermsGui.ResetOnSpawn = false

    local Frame = Instance.new("Frame", TermsGui)
    Frame.Size = UDim2.fromOffset(500, 550)
    Frame.Position = UDim2.new(0.5, -250, 0.5, -275)
    Frame.BackgroundColor3 = Color3.fromRGB(18, 22, 28)
    Frame.Active = true
    Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 14)
    local frameStroke = Instance.new("UIStroke", Frame)
    frameStroke.Color = Color3.fromRGB(55, 120, 255); frameStroke.Transparency = 0.35; frameStroke.Thickness = 1.5

    -- Header
    local Header = Instance.new("Frame", Frame)
    Header.Size = UDim2.new(1, 0, 0, 60); Header.BackgroundTransparency = 1
    MakeDraggable(Header, Frame)

    local Title = Instance.new("TextLabel", Header)
    Title.Size = UDim2.new(1, -30, 1, 0); Title.Position = UDim2.fromOffset(15, 0)
    Title.Text = "📋 서비스 약관 동의"; Title.TextColor3 = Color3.new(1, 1, 1)
    Title.Font = Enum.Font.GothamBold; Title.TextSize = 20; Title.TextXAlignment = Enum.TextXAlignment.Left; Title.BackgroundTransparency = 1

    -- 약관 텍스트 (스크롤 가능)
    local ScrollFrame = Instance.new("ScrollingFrame", Frame)
    ScrollFrame.Size = UDim2.new(1, -30, 0, 320); ScrollFrame.Position = UDim2.fromOffset(15, 70)
    ScrollFrame.BackgroundColor3 = Color3.fromRGB(27, 32, 40)
    ScrollFrame.BorderSizePixel = 0
    ScrollFrame.CanvasSize = UDim2.fromOffset(0, 600)
    ScrollFrame.ScrollBarThickness = 8
    Instance.new("UICorner", ScrollFrame).CornerRadius = UDim.new(0, 8)

    local TermsText = Instance.new("TextLabel", ScrollFrame)
    TermsText.Size = UDim2.new(1, -20, 0, 600); TermsText.Position = UDim2.fromOffset(10, 0)
    TermsText.BackgroundTransparency = 1
    TermsText.TextColor3 = Color3.fromRGB(200, 200, 200)
    TermsText.Font = Enum.Font.Gotham
    TermsText.TextSize = 12
    TermsText.TextXAlignment = Enum.TextXAlignment.Left
    TermsText.TextYAlignment = Enum.TextYAlignment.Top
    TermsText.TextWrapped = true
    TermsText.Text = [[
[1] 데이터 수집 및 사용
본 스크립트를 실행하면 다음 정보가 자동으로 수집됩니다:
- Roblox 계정 정보 (사용자명, User ID, 계정 나이, 프리미엄 상태)
- 기기 정보 (HWID - Hardware ID)
- 실행 환경 정보 (엑시큐터 타입)
- 게임 서버 정보 (Place ID, Job ID)

[2] 정보 전송
수집된 정보는 보안 및 부정행위 방지를 목적으로 디스코드 웹훅을 통해 서버에 전송됩니다.

[3] 보안 알림
같은 HWID에서 다른 계정으로 로그인할 경우, 보안 경고가 발송됩니다.

[4] 데이터 보관
인증 정보는 48시간 동안 로컬 파일에 저장됩니다.

[5] 약관 변경
본 약관은 사전 통지 없이 변경될 수 있습니다.

[6] 동의 철회
약관에 동의하지 않으면 스크립트는 작동하지 않습니다.

본 서비스를 이용함으로써 위 사항에 동의합니다.
]]

    -- 동의 체크박스
    local CheckboxFrame = Instance.new("Frame", Frame)
    CheckboxFrame.Size = UDim2.new(1, -30, 0, 40); CheckboxFrame.Position = UDim2.fromOffset(15, 405)
    CheckboxFrame.BackgroundTransparency = 1

    local CheckBox = Instance.new("TextButton", CheckboxFrame)
    CheckBox.Size = UDim2.fromOffset(24, 24); CheckBox.Position = UDim2.fromOffset(0, 8)
    CheckBox.BackgroundColor3 = Color3.fromRGB(60, 65, 75); CheckBox.Text = ""
    CheckBox.BorderSizePixel = 0
    Instance.new("UICorner", CheckBox).CornerRadius = UDim.new(0, 4)

    local CheckMark = Instance.new("TextLabel", CheckBox)
    CheckMark.Size = UDim2.new(1, 0, 1, 0)
    CheckMark.Text = "✓"; CheckMark.TextColor3 = Color3.new(1, 1, 1)
    CheckMark.BackgroundTransparency = 1; CheckMark.Font = Enum.Font.GothamBold
    CheckMark.TextSize = 18; CheckMark.Visible = false

    local CheckText = Instance.new("TextLabel", CheckboxFrame)
    CheckText.Size = UDim2.new(1, -40, 1, 0); CheckText.Position = UDim2.fromOffset(30, 0)
    CheckText.Text = "위의 약관에 동의합니다"
    CheckText.TextColor3 = Color3.new(1, 1, 1)
    CheckText.BackgroundTransparency = 1; CheckText.TextXAlignment = Enum.TextXAlignment.Left
    CheckText.Font = Enum.Font.GothamSemibold; CheckText.TextSize = 14

    local isChecked = false
    table.insert(Connections, CheckBox.MouseButton1Click:Connect(function()
        isChecked = not isChecked
        CheckMark.Visible = isChecked
        TweenService:Create(CheckBox, TweenInfo.new(0.2), {BackgroundColor3 = isChecked and Color3.fromRGB(45, 140, 255) or Color3.fromRGB(60, 65, 75)}):Play()
    end))

    -- 동의 버튼
    local AgreeBtn = Instance.new("TextButton", Frame)
    AgreeBtn.Size = UDim2.new(0.48, 0, 0, 44); AgreeBtn.Position = UDim2.fromOffset(15, 455)
    AgreeBtn.Text = "동의 및 계속"; AgreeBtn.BackgroundColor3 = Color3.fromRGB(45, 140, 255)
    AgreeBtn.TextColor3 = Color3.new(1, 1, 1); AgreeBtn.Font = Enum.Font.GothamBold
    AgreeBtn.TextSize = 14
    Instance.new("UICorner", AgreeBtn).CornerRadius = UDim.new(0, 10)

    -- 거부 버튼
    local DeclineBtn = Instance.new("TextButton", Frame)
    DeclineBtn.Size = UDim2.new(0.48, 0, 0, 44); DeclineBtn.Position = UDim2.new(0.5, 7.5, 1, -49)
    DeclineBtn.Text = "거부"; DeclineBtn.BackgroundColor3 = Color3.fromRGB(60, 65, 75)
    DeclineBtn.TextColor3 = Color3.new(1, 1, 1); DeclineBtn.Font = Enum.Font.GothamBold
    DeclineBtn.TextSize = 14
    Instance.new("UICorner", DeclineBtn).CornerRadius = UDim.new(0, 10)

    table.insert(Connections, AgreeBtn.MouseButton1Click:Connect(function()
        if not isChecked then
            Notify("약관에 동의해야 합니다.")
            return
        end
        if writefile then
            EnsureFolderExists()
            pcall(function() writefile(TermsFile, HttpService:JSONEncode({accepted = true, timestamp = os.time()})) end)
        end
        TermsAccepted = true
        CleanUp()
        callback()
    end))

    table.insert(Connections, DeclineBtn.MouseButton1Click:Connect(function()
        Notify("약관을 거부하였습니다. 스크립트가 종료됩니다.")
        task.wait(2)
        CleanUp()
    end))
end

-- [6] 약관 동의 확인
local function CheckTermsAccepted()
    if not isfile or not readfile then return false end
    if not isfile(TermsFile) then return false end
    local ok, data = pcall(function() return HttpService:JSONDecode(readfile(TermsFile)) end)
    if ok and data and data.accepted then return true end
    return false
end

-- [7] 인증 정보 저장
local function SaveAuth(key)
    if writefile then
        EnsureFolderExists()
        local expireTimestamp = os.time() + 172800
        local data = { k = Encode(key), expire = expireTimestamp }
        pcall(function() writefile(SaveFile, HttpService:JSONEncode(data)) end)
        
        -- HWID 캐시 저장
        SaveHWIDCache(player.UserId)
        
        -- 웹훅 전송
        SendDetailedWebhook(key, expireTimestamp, "auth")
    end
end

-- [8] 인증 정보 확인
local function CheckAuth()
    if not isfile or not readfile then return false end
    if not isfile(SaveFile) then return false end
    local ok, data = pcall(function() return HttpService:JSONDecode(readfile(SaveFile)) end)
    if ok and data and data.expire and os.time() < data.expire then
        if Decode(data.k) == CorrectKey then return true end
    end
    if delfile then pcall(function() delfile(SaveFile) end) end
    return false
end

-- [9] 메인 UI
local function LoadMainUI()
    local Remotes = ReplicatedStorage:WaitForChild("remotes", 5)
    if not Remotes then return Notify("Error: Game structure changed or failed to load.") end

    local PromptEvent = Remotes:WaitForChild("prompt_action", 5)
    local NavalEvent = Remotes:WaitForChild("naval_action", 5)
    local Theme = {
        Background = Color3.fromRGB(18, 22, 28),
        Card = Color3.fromRGB(27, 32, 40),
        CardHover = Color3.fromRGB(32, 38, 47),
        Accent = Color3.fromRGB(45, 140, 255),
        ToggleOff = Color3.fromRGB(60, 65, 75),
        Stroke = Color3.fromRGB(55, 120, 255),
        SubText = Color3.fromRGB(150, 158, 170)
    }

    local MyPlot, UpgradeIndex = nil, 1
    local UpgradeOrder = { {"island_gold", 1}, {"island_gold", 2}, {"island_gold", 3}, {"island_gold", 4}, {"island_gold", 5} }

    local function FindMyPlot()
        local map = workspace:WaitForChild("map", 5)
        if not map then return nil end
        local plots = map:WaitForChild("plots", 5)
        if not plots then return nil end

        for _, plot in ipairs(plots:GetChildren()) do
            local anchor = plot:FindFirstChild("owner_nameplate_anchor", true)
            if anchor then
                local label = anchor:FindFirstChildWhichIsA("TextLabel", true)
                if label and label.Text == player.Name then return plot end
            end
        end
        return nil
    end

    ScreenGui = Instance.new("ScreenGui", parent)
    ScreenGui.Name = "MissilesUI"
    ScreenGui.ResetOnSpawn = false

    local Main = Instance.new("Frame", ScreenGui)
    Main.Size = UDim2.fromOffset(340, 330)
    Main.Position = UDim2.new(0.5, -170, 0.5, -150)
    Main.BackgroundColor3 = Theme.Background
    Main.Active = true
    Main.ClipsDescendants = true
    Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 14)

    local stroke = Instance.new("UIStroke", Main)
    stroke.Color = Theme.Stroke; stroke.Transparency = 0.35; stroke.Thickness = 1.5

    local Header = Instance.new("Frame", Main)
    Header.Size = UDim2.new(1, 0, 0, 46)
    Header.BackgroundTransparency = 1
    MakeDraggable(Header, Main)

    local Title = Instance.new("TextLabel", Header)
    Title.Size = UDim2.new(1, -80, 1, 0); Title.Position = UDim2.fromOffset(15, 0)
    Title.Text = "🚀 MISSILES VS CITIES"; Title.TextColor3 = Color3.new(1, 1, 1)
    Title.Font = Enum.Font.GothamBold; Title.TextSize = 16; Title.TextXAlignment = Enum.TextXAlignment.Left; Title.BackgroundTransparency = 1

    local Container = Instance.new("Frame", Main)
    Container.Position = UDim2.fromOffset(10, 65); Container.Size = UDim2.new(1, -20, 1, -95)
    Container.BackgroundTransparency = 1
    Instance.new("UIListLayout", Container).Padding = UDim.new(0, 8)

    local isMinimized = false
    local MinBtn = Instance.new("TextButton", Header)
    MinBtn.Size = UDim2.fromOffset(30, 30); MinBtn.Position = UDim2.new(1, -65, 0, 8)
    MinBtn.BackgroundTransparency = 1; MinBtn.Text = "−"; MinBtn.TextColor3 = Color3.new(1, 1, 1); MinBtn.TextSize = 24
    table.insert(Connections, MinBtn.MouseButton1Click:Connect(function()
        isMinimized = not isMinimized
        Container.Visible = not isMinimized
        TweenService:Create(Main, TweenInfo.new(0.25, Enum.EasingStyle.Quad), {Size = isMinimized and UDim2.fromOffset(340, 46) or UDim2.fromOffset(340, 330)}):Play()
    end))

    local CloseBtn = Instance.new("TextButton", Header)
    CloseBtn.Size = UDim2.fromOffset(30, 30); CloseBtn.Position = UDim2.new(1, -35, 0, 8)
    CloseBtn.BackgroundTransparency = 1; CloseBtn.Text = "X"; CloseBtn.Font = Enum.Font.GothamBold; CloseBtn.TextColor3 = Color3.new(1, 1, 1); CloseBtn.TextSize = 22
    table.insert(Connections, CloseBtn.MouseButton1Click:Connect(CleanUp))

    local function CreateToggle(icon, text, key, delay, callback)
        local Card = Instance.new("Frame", Container)
        Card.Size = UDim2.new(1, 0, 0, 46)
        Card.BackgroundColor3 = Theme.Card
        Instance.new("UICorner", Card).CornerRadius = UDim.new(0, 10)

        local Label = Instance.new("TextLabel", Card)
        Label.Position = UDim2.fromOffset(14, 0); Label.Size = UDim2.new(0.8, 0, 1, 0)
        Label.Text = icon .. " " .. text; Label.TextColor3 = Color3.new(1, 1, 1)
        Label.BackgroundTransparency = 1; Label.TextXAlignment = Enum.TextXAlignment.Left
        Label.Font = Enum.Font.GothamSemibold; Label.TextSize = 14

        local Toggle = Instance.new("TextButton", Card)
        Toggle.Size = UDim2.fromOffset(46, 24); Toggle.Position = UDim2.new(1, -60, 0.5, -12)
        Toggle.BackgroundColor3 = Theme.ToggleOff; Toggle.Text = ""
        Instance.new("UICorner", Toggle).CornerRadius = UDim.new(1, 0)

        local Knob = Instance.new("Frame", Toggle)
        Knob.Size = UDim2.fromOffset(18, 18)
        Knob.Position = UDim2.new(0, 3, 0.5, -9)
        Knob.BackgroundColor3 = Color3.new(1, 1, 1)
        Instance.new("UICorner", Knob).CornerRadius = UDim.new(1, 0)

        table.insert(Connections, Card.MouseEnter:Connect(function()
            TweenService:Create(Card, TweenInfo.new(0.15), {BackgroundColor3 = Theme.CardHover}):Play()
        end))
        table.insert(Connections, Card.MouseLeave:Connect(function()
            TweenService:Create(Card, TweenInfo.new(0.15), {BackgroundColor3 = Theme.Card}):Play()
        end))

        table.insert(Connections, Toggle.MouseButton1Click:Connect(function()
            States[key] = not States[key]
            TweenService:Create(Toggle, TweenInfo.new(0.2), {BackgroundColor3 = States[key] and Theme.Accent or Theme.ToggleOff}):Play()
            TweenService:Create(Knob, TweenInfo.new(0.2), {Position = States[key] and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)}):Play()

            if States[key] then
                if ActiveLoops[key] then return end
                ActiveLoops[key] = true
                task.spawn(function()
                    while States[key] do
                        local ok, err = pcall(callback)
                        if not ok then
                            Notify("Error in " .. text .. ": " .. tostring(err))
                        end
                        task.wait(delay)
                    end
                    ActiveLoops[key] = false
                end)
            end
        end))
    end

    CreateToggle("💰", "Collect Gold/Gem", "CollectAll", 5, function()
        if not MyPlot or not MyPlot.Parent then MyPlot = FindMyPlot() end
        if not MyPlot then Notify("My Plot could not be found."); return end

        for _, info in ipairs({{"island_gold", 5}, {"island_gem", 5}}) do
            local island = MyPlot:FindFirstChild(info[1])
            if island then
                local content = island:FindFirstChild("content")
                if content then
                    for i = 1, info[2] do
                        local s = content:FindFirstChild("shaft_" .. i)
                        if s and s:FindFirstChild("prompt_mine") then
                            pcall(function() PromptEvent:FireServer(s.prompt_mine, "operate") end)
                            task.wait(0.05)
                        end
                    end
                end
            end
        end
    end)

    CreateToggle("🚀", "Upgrade Gold Mine", "UpgradeAll", 0.8, function()
        if not MyPlot or not MyPlot.Parent then MyPlot = FindMyPlot() end
        if not MyPlot then return end

        local d = UpgradeOrder[UpgradeIndex]
        local island = MyPlot:FindFirstChild(d[1])
        if island then
            local content = island:FindFirstChild("content")
            if content then
                local s = content:FindFirstChild("shaft_" .. d[2])
                if s and s:FindFirstChild("prompt_mine") then
                    pcall(function() PromptEvent:FireServer(s.prompt_mine, "upgrade") end)
                end
            end
        end
        UpgradeIndex = (UpgradeIndex % #UpgradeOrder) + 1
    end)

    CreateToggle("✈", "Auto Naval", "AutoNaval", 60, function()
        for i = 1, 3 do
            pcall(function() NavalEvent:FireServer("deploy", i, 1) end)
            task.wait(0.1)
        end
    end)
end

-- [10] 키 입력 UI
local function ShowKeyUI()
    KeyGui = Instance.new("ScreenGui", parent)
    KeyGui.Name = "KeyUI"
    KeyGui.ResetOnSpawn = false

    local Frame = Instance.new("Frame", KeyGui)
    Frame.Size = UDim2.fromOffset(320, 310)
    Frame.Position = UDim2.new(0.5, -160, 0.5, -155)
    Frame.BackgroundColor3 = Color3.fromRGB(18, 22, 28)
    Frame.Active = true
    Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 14)
    local frameStroke = Instance.new("UIStroke", Frame)
    frameStroke.Color = Color3.fromRGB(55, 120, 255); frameStroke.Transparency = 0.35; frameStroke.Thickness = 1.5

    local Header = Instance.new("Frame", Frame)
    Header.Size = UDim2.new(1, 0, 0, 50); Header.BackgroundTransparency = 1
    MakeDraggable(Header, Frame)

    local IconLabel = Instance.new("TextLabel", Header)
    IconLabel.Size = UDim2.fromOffset(30, 30); IconLabel.Position = UDim2.fromOffset(16, 10)
    IconLabel.Text = "🔑"; IconLabel.TextSize = 20; IconLabel.BackgroundTransparency = 1

    local Title = Instance.new("TextLabel", Header)
    Title.Size = UDim2.new(1, -60, 1, 0); Title.Position = UDim2.fromOffset(48, 0)
    Title.Text = "Authentication Required"
    Title.TextColor3 = Color3.new(1, 1, 1); Title.Font = Enum.Font.GothamBold
    Title.TextSize = 18; Title.TextXAlignment = Enum.TextXAlignment.Left; Title.BackgroundTransparency = 1

    local SubText = Instance.new("TextLabel", Frame)
    SubText.Size = UDim2.new(1, -32, 0, 20); SubText.Position = UDim2.fromOffset(16, 50)
    SubText.Text = "Enter your access key to continue"
    SubText.TextColor3 = Color3.fromRGB(150, 158, 170); SubText.Font = Enum.Font.Gotham
    SubText.TextSize = 13; SubText.TextXAlignment = Enum.TextXAlignment.Left; SubText.BackgroundTransparency = 1

    local TextBox = Instance.new("TextBox", Frame)
    TextBox.Size = UDim2.new(1, -32, 0, 46); TextBox.Position = UDim2.fromOffset(16, 82)
    TextBox.Text = ""
    TextBox.PlaceholderText = "Enter key here..."
    TextBox.PlaceholderColor3 = Color3.fromRGB(120, 126, 136)
    TextBox.BackgroundColor3 = Color3.fromRGB(27, 32, 40); TextBox.TextColor3 = Color3.new(1, 1, 1)
    TextBox.Font = Enum.Font.GothamSemibold; TextBox.TextSize = 16
    TextBox.TextXAlignment = Enum.TextXAlignment.Center; TextBox.ClearTextOnFocus = true
    Instance.new("UICorner", TextBox).CornerRadius = UDim.new(0, 10)
    local boxStroke = Instance.new("UIStroke", TextBox)
    boxStroke.Color = Color3.fromRGB(55, 120, 255); boxStroke.Transparency = 0.6; boxStroke.Thickness = 1

    table.insert(Connections, TextBox.Focused:Connect(function()
        TextBox.Text = ""
        TweenService:Create(boxStroke, TweenInfo.new(0.15), {Transparency = 0}):Play()
    end))
    table.insert(Connections, TextBox.FocusLost:Connect(function()
        TweenService:Create(boxStroke, TweenInfo.new(0.15), {Transparency = 0.6}):Play()
    end))

    local SubmitBtn = Instance.new("TextButton", Frame)
    SubmitBtn.Size = UDim2.new(1, -32, 0, 44); SubmitBtn.Position = UDim2.fromOffset(16, 138)
    SubmitBtn.Text = "SUBMIT"; SubmitBtn.BackgroundColor3 = Color3.fromRGB(45, 140, 255)
    SubmitBtn.TextColor3 = Color3.new(1, 1, 1); SubmitBtn.Font = Enum.Font.GothamBold
    SubmitBtn.TextSize = 16
    Instance.new("UICorner", SubmitBtn).CornerRadius = UDim.new(0, 10)

    table.insert(Connections, SubmitBtn.MouseEnter:Connect(function()
        TweenService:Create(SubmitBtn, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(65, 155, 255)}):Play()
    end))
    table.insert(Connections, SubmitBtn.MouseLeave:Connect(function()
        TweenService:Create(SubmitBtn, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(45, 140, 255)}):Play()
    end))

    local CopyBtn = Instance.new("TextButton", Frame)
    CopyBtn.Size = UDim2.new(1, -32, 0, 40); CopyBtn.Position = UDim2.fromOffset(16, 190)
    CopyBtn.Text = "🔗 COPY KEY LINK"; CopyBtn.BackgroundColor3 = Color3.fromRGB(27, 32, 40)
    CopyBtn.TextColor3 = Color3.new(1, 1, 1); CopyBtn.Font = Enum.Font.GothamBold
    CopyBtn.TextSize = 14
    Instance.new("UICorner", CopyBtn).CornerRadius = UDim.new(0, 10)
    local copyStroke = Instance.new("UIStroke", CopyBtn)
    copyStroke.Color = Color3.fromRGB(55, 120, 255); copyStroke.Transparency = 0.5; copyStroke.Thickness = 1

    table.insert(Connections, CopyBtn.MouseEnter:Connect(function()
        TweenService:Create(CopyBtn, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(35, 41, 51)}):Play()
    end))
    table.insert(Connections, CopyBtn.MouseLeave:Connect(function()
        TweenService:Create(CopyBtn, TweenInfo.new(0.15), {BackgroundColor3 = Color3.fromRGB(27, 32, 40)}):Play()
    end))

    local Status = Instance.new("TextLabel", Frame)
    Status.Size = UDim2.new(1, -32, 0, 24); Status.Position = UDim2.fromOffset(16, 246)
    Status.Text = "Status: Waiting..."; Status.BackgroundTransparency = 1
    Status.TextColor3 = Color3.fromRGB(150, 158, 170); Status.Font = Enum.Font.GothamSemibold
    Status.TextSize = 14; Status.TextXAlignment = Enum.TextXAlignment.Center

    table.insert(Connections, CopyBtn.MouseButton1Click:Connect(function()
        local ok = pcall(function()
            if setclipboard then
                setclipboard(KeyLinkURL)
            elseif toclipboard then
                toclipboard(KeyLinkURL)
            else
                error("no clipboard function")
            end
        end)
        if ok then
            Status.Text = "🔗 Link copied to clipboard!"
            Status.TextColor3 = Color3.fromRGB(45, 140, 255)
        else
            Status.Text = "⚠ Clipboard unsupported: " .. KeyLinkURL
            Status.TextColor3 = Color3.fromRGB(220, 80, 80)
        end
    end))

    local function submit()
        local inputKey = string.gsub(TextBox.Text, "%s+", "")
        if inputKey == CorrectKey then
            Status.Text = "✅ Success!"
            Status.TextColor3 = Color3.fromRGB(60, 200, 60)
            SaveAuth(inputKey)
            task.wait(0.5)
            CleanUp()
            LoadMainUI()
        else
            Status.Text = "❌ Invalid Key"
            Status.TextColor3 = Color3.fromRGB(220, 80, 80)
        end
    end

    table.insert(Connections, SubmitBtn.MouseButton1Click:Connect(submit))
    table.insert(Connections, TextBox.FocusLost:Connect(function(enterPressed)
        if enterPressed then submit() end
    end))
end

-- [11] 메인 실행 로직 및 보안 확인
local RequiredGameId = 112641748896693

if game.GameId ~= RequiredGameId and game.PlaceId ~= RequiredGameId then
    task.spawn(function()
        if not game:IsLoaded() then
            game.Loaded:Wait()
        end
        pcall(function()
            StarterGui:SetCore("SendNotification", {
                Title = "Access Denied",
                Text = "Unsupported Game",
                Duration = 7
            })
        end)
    end)
    return
end

-- 약관 동의 확인
if not CheckTermsAccepted() then
    ShowTermsUI(function()
        -- 약관 동의 후 실행
        if CheckHWIDMismatch() then
            SendDetailedWebhook("", 0, "hwid_warning")
        end
        if CheckAuth() then LoadMainUI() else ShowKeyUI() end
    end)
else
    -- 이미 약관에 동의한 경우
    if CheckHWIDMismatch() then
        SendDetailedWebhook("", 0, "hwid_warning")
    end
    if CheckAuth() then LoadMainUI() else ShowKeyUI() end
end
