-- TZ HUB V32 - AUTO-TRACKING STORM EDITION
if not game:IsLoaded() then game.Loaded:Wait() end

local p = game.Players.LocalPlayer
local pGui = p:WaitForChild("PlayerGui")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

-- CONFIGURAÇÕES
local ArcadePos = Vector3.new(901.6, -7.7, -15.8)
local DeepLevel, SkyLevel, TravelHeight = 25, 90, 150
local SpeedArcade, SpeedStorm = 0.8, 0.8

local AreaCoords = {
    ["legendary"] = Vector3.new(901.6, 70, -15.8), ["lendária"] = Vector3.new(901.6, 70, -15.8),
    ["mythical"] = Vector3.new(1500, 70, 200), ["mítica"] = Vector3.new(1500, 70, 200),
    ["epic"] = Vector3.new(500, 70, -100), ["épica"] = Vector3.new(500, 70, -100)
}

-- INTERFACE (TZ HUB V32)
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local ScrollingFrame = Instance.new("ScrollingFrame")
local Title = Instance.new("TextLabel")
local CloseBtn = Instance.new("TextButton")
local MinimizeBtn = Instance.new("TextButton")

local FrameSizeFull, FrameSizeMin = UDim2.new(0, 340, 0, 320), UDim2.new(0, 340, 0, 45)
pcall(function() ScreenGui.Parent = game:GetService("CoreGui") end)
