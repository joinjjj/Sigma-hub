# Sigma-hub
Muito Sigma muito
-- Admin Script Universal para uso autorizado em servidor privado
-- Autor: Chatgpt para usuário autorizado

-- CONFIGURAÇÃO
local AdminUserId = 123456789 -- << COLOQUE SEU ID AQUI

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

-- Criar RemoteEvents
local AdminFolder = Instance.new("Folder", ReplicatedStorage)
AdminFolder.Name = "AdminEvents"

local FlyEvent = Instance.new("RemoteEvent", AdminFolder)
FlyEvent.Name = "FlyEvent"

local MusicEvent = Instance.new("RemoteEvent", AdminFolder)
MusicEvent.Name = "MusicEvent"

local TrollEvent = Instance.new("RemoteEvent", AdminFolder)
TrollEvent.Name = "TrollEvent"

local KickEvent = Instance.new("RemoteEvent", AdminFolder)
KickEvent.Name = "KickEvent"

-- Verifica se é admin
local function isAdmin(player)
    return player.UserId == AdminUserId
end

-- Kick
KickEvent.OnServerEvent:Connect(function(player, targetName)
    if isAdmin(player) then
        local target = Players:FindFirstChild(targetName)
        if target then
            target:Kick("Você foi removido pelo administrador.")
        end
    end
end)

-- Música
MusicEvent.OnServerEvent:Connect(function(player, soundId)
    if isAdmin(player) then
        local sound = Instance.new("Sound")
        sound.SoundId = "rbxassetid://" .. tostring(soundId)
        sound.Volume = 5
        sound.Looped = true
        sound.PlayOnRemove = true
        sound.Parent = workspace
        sound:Play()
    end
end)

-- Troll
TrollEvent.OnServerEvent:Connect(function(player, targetName)
    if isAdmin(player) then
        local target = Players:FindFirstChild(targetName)
        if target and target.Character then
            local char = target.Character
            local explosion = Instance.new("Explosion", workspace)
            explosion.Position = char.HumanoidRootPart.Position
            explosion.BlastRadius = 5
            explosion.BlastPressure = 0
            explosion.Visible = true
        end
    end
end)

-- Fly
FlyEvent.OnServerEvent:Connect(function(player)
    if isAdmin(player) then
        FlyEvent:FireClient(player)
    end
end)

-- Client-side injection para Fly e comandos de chat
Players.PlayerAdded:Connect(function(plr)
    if plr.UserId == AdminUserId then
        plr.CharacterAdded:Connect(function()
            local scriptSrc = [[
                local ReplicatedStorage = game:GetService("ReplicatedStorage")
                local Players = game:GetService("Players")
                local player = Players.LocalPlayer

                local events = ReplicatedStorage:WaitForChild("AdminEvents")
                local flying = false
                local speed = 50

                local function fly()
                    local HRP = player.Character:WaitForChild("HumanoidRootPart")
                    local bv = Instance.new("BodyVelocity")
                    bv.Velocity = Vector3.new(0, 0, 0)
                    bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
                    bv.Parent = HRP

                    flying = true

                    local UIS = game:GetService("UserInputService")
                    UIS.InputBegan:Connect(function(input)
                        if flying and input.KeyCode == Enum.KeyCode.Space then
                            bv.Velocity = Vector3.new(0, speed, 0)
                        elseif flying and input.KeyCode == Enum.KeyCode.LeftShift then
                            bv.Velocity = Vector3.new(0, -speed, 0)
                        end
                    end)

                    UIS.InputEnded:Connect(function(input)
                        if flying and (input.KeyCode == Enum.KeyCode.Space or input.KeyCode == Enum.KeyCode.LeftShift) then
                            bv.Velocity = Vector3.new(0, 0, 0)
                        end
                    end)
                end

                events.FlyEvent.OnClientEvent:Connect(function()
                    if not flying then fly() end
                end)

                player.Chatted:Connect(function(msg)
                    local args = msg:split(" ")
                    if args[1] == "!fly" then
                        events.FlyEvent:FireServer()
                    elseif args[1] == "!kick" and args[2] then
                        events.KickEvent:FireServer(args[2])
                    elseif args[1] == "!music" and args[2] then
                        events.MusicEvent:FireServer(tonumber(args[2]))
                    elseif args[1] == "!troll" and args[2] then
                        events.TrollEvent:FireServer(args[2])
                    end
                end)
            ]]
            local localScript = Instance.new("LocalScript")
            localScript.Source = scriptSrc
            localScript.Parent = plr:WaitForChild("PlayerGui")
        end)
    end
end)
