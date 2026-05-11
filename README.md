-- [[ SCRIPT DE CÓDIGO ABERTO ]] --
local redzlib = loadstring(game:HttpGet("https://raw.githubusercontent.com/linhmcfake/LuaLibrary/refs/heads/main/RedzLibraryV5.lua"))()

-- Criação da Janela Principal
local Window = redzlib:MakeWindow({
    Title = "shadowHub : Blox Fruits",
    SubTitle = "by Discord NightShadow",
    SaveFolder = "shadowhub_config.json",
    Theme = "Dark"
})

-- Botão de Minimizar
Window:AddMinimizeButton({
    Button = {
        Image = "rbxassetid://81996994508174",
        BackgroundTransparency = 0
    },
    Corner = { CornerRadius = UDim.new(0, 5) }
})

-- Abas
local TabDiscord  = Window:MakeTab({"Discord", "rbxassetid://86641106722992"})
local TabFarm     = Window:MakeTab({"Farm", "home"})
local TabEvent    = Window:MakeTab({"Evento", "waves"})
local TabItems    = Window:MakeTab({"Itens", "swords"})
local TabStats    = Window:MakeTab({"Status", "gem"})
local TabSettings = Window:MakeTab({"Config", "settings"})

TabFarm:AddToggle({
    Name = "Auto Farm Random & Slap",
    Description = "Teleporta para players aleatórios e ataca continuamente",
    Default = false,

    Callback = function(Value)
        _G.AutoFarmPlayers = Value

        local Players = game:GetService("Players")
        local LP = Players.LocalPlayer
        local RS = game:GetService("ReplicatedStorage")

        local SlapRemote = RS:WaitForChild("Remotes"):WaitForChild("Slap")

        -- Pega player aleatório válido
        local function getRandomPlayer()
            local targets = {}

            for _, plr in ipairs(Players:GetPlayers()) do
                if plr ~= LP
                and plr.Character
                and plr.Character:FindFirstChild("HumanoidRootPart")
                and plr.Character:FindFirstChild("Humanoid")
                and plr.Character.Humanoid.Health > 0 then
                    table.insert(targets, plr)
                end
            end

            if #targets > 0 then
                return targets[math.random(1, #targets)]
            end

            return nil
        end

        task.spawn(function()
            while _G.AutoFarmPlayers do
                local target = getRandomPlayer()

                if target and target.Character then
                    local targetHumanoid = target.Character:FindFirstChild("Humanoid")
                    local hrp = target.Character:FindFirstChild("HumanoidRootPart")

                    while _G.AutoFarmPlayers
                    and target.Character
                    and hrp
                    and targetHumanoid
                    and targetHumanoid.Health > 0 do

                        pcall(function()
                            local myChar = LP.Character
                            local myHRP = myChar and myChar:FindFirstChild("HumanoidRootPart")

                            if myHRP then
                                -- Teleporta atrás do player
                                myHRP.CFrame = hrp.CFrame * CFrame.new(0, 0, 2)

                                -- Ataque
                                SlapRemote:FireServer(hrp, "Slap")
                            end
                        end)

                        -- Atualiza HRP caso respawne
                        hrp = target.Character:FindFirstChild("HumanoidRootPart")

                        -- Sai se cair do mapa
                        if hrp and hrp.Position.Y < -50 then
                            break
                        end

                        task.wait(0.05)
                    end
                end

                task.wait(0.2)
            end
        end)
    end
})

local VirtualUser = game:GetService("VirtualUser")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

local LocalPlayer = Players.LocalPlayer
local SlapRemote = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("Slap")

_G.AutoSlap = false

TabFarm:AddToggle({
    Name = "Ataque Infinito",
    Description = "Spam infinito de slap + clique automático",
    Default = false,

    Callback = function(Value)
        _G.AutoSlap = Value

        if Value then
            task.spawn(function()
                while _G.AutoSlap do
                    pcall(function()
                        local Character = LocalPlayer.Character
                        local Root = Character and Character:FindFirstChild("HumanoidRootPart")

                        if Root then
                            -- dispara vários ataques ao mesmo tempo
                            for i = 1, 15 do
                                SlapRemote:FireServer(
                                    "MARKER",
                                    Root.CFrame,
                                    "Slap"
                                )
                            end
                        end
                    end)

                    task.wait() -- velocidade máxima
                end
            end)

            task.spawn(function()
                while _G.AutoSlap do
                    pcall(function()
                        VirtualUser:CaptureController()

                        -- clique infinito
                        VirtualUser:Button1Down(
                            Vector2.new(9999, 9999),
                            workspace.CurrentCamera.CFrame
                        )

                        task.wait()

                        VirtualUser:Button1Up(
                            Vector2.new(9999, 9999),
                            workspace.CurrentCamera.CFrame
                        )
                    end)

                    task.wait()
                end
            end)
        end
    end
})
