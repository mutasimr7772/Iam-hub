-- ==========================================
--  BLOX FRUITS ULTIMATE MAX GRIND HUB
--  Features: Auto-Everything, Kaitun, All Weapons
-- ==========================================

print("Initializing Master Kaitun Hub...")

-- QUICK TOGGLE HUB SELECTOR (Change true to false to choose your UI)
_G.LoadSpeedHub = true   -- Excellent for Auto-Farming & Fast Attack
_G.LoadWNHub    = false  -- Master Item & Weapon Collector
_G.LoadRedzHub  = false  -- Best optimized UI for Mobile/Low Storage Devices

if _G.LoadSpeedHub then
    -- Speed Hub X (Incredibly stable Kaitun progression)
    loadstring(game:HttpGet("https://raw.githubusercontent.com/AhmadV99/SpeedHubX/main/SpeedHubX.lua"))()

elseif _G.LoadWNHub then
    -- W-Nee Hub (Deep weapon logic for CDK, Soul Guitar, Godhuman)
    loadstring(game:HttpGet("https://raw.githubusercontent.com/W-NeeHub/W-NeeHub/main/Loader.lua"))()

elseif _G.LoadRedzHub then
    -- Redz Hub V5 (Highly lightweight, low-lag, great for iPad/Mobile)
    loadstring(game:HttpGet("https://raw.githubusercontent.com/REDZ39/RedzHubV5/main/Source.lua"))()
end
