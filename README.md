plr:FindFirstChild("Backpack")
            if backpack then
                backpack.ChildAdded:Connect(function(tool)
                    if giftOn and tool:IsA("Tool") then
                        notify("Gift Grabber", plr.Name .. " equipped " .. tool.Name)
                    end
                end)
            end
        end
    end
    local function enableGiftGrabber()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character then
                hideCharacter(plr.Character)
            end
            if plr ~= LocalPlayer then
                watchTools(plr)
            end
        end
        playerAddedConn = Players.PlayerAdded:Connect(function(plr)
            if plr ~= LocalPlayer then
                watchTools(plr)
            end
        end)
    end
    local function disableGiftGrabber()
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= LocalPlayer and plr.Character then
                showCharacter(plr.Character)
            end
        end
        for plr, conn in pairs(toolConns) do
            if conn then conn:Disconnect() end
        end
        toolConns = {}
        if playerAddedConn then playerAddedConn:Disconnect() playerAddedConn = nil end
    end

    giftBtn.MouseButton1Click:Connect(function()
        giftOn = not giftOn
        if giftOn then
            giftBtn.Text = "Gift Grabber: ON"
            giftBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
            enableGiftGrabber()
        else
            giftBtn.Text = "Gift Grabber: OFF"
            giftBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
            disableGiftGrabber()
        end
    end)
    autoBtn.MouseButton1Click:Connect(function()
        autoOn = not autoOn
        if autoOn then
            autoBtn.Text = "Auto Accept: ON"
            autoBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
        else
            autoBtn.Text = "Auto Accept: OFF"
            autoBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
        end
    end)
    rejoinBtn.MouseButton1Click:Connect(function()
        notify("Gift Grabber", "Please rejoin to make the script run perfectly")
        task.wait(2)
        TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LocalPlayer)
    end)
end)
