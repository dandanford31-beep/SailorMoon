while game.GameId == 0 do task.wait() end
if game.GameId ~= 6035872082 then return end

local Players, Lighting, CP = game:GetService("Players"), game:GetService("Lighting"), game:GetService("ContentProvider")
local getA = getcustomasset or getsynasset
local hasC = (type(getA) == "function") and (type(writefile) == "function") and (type(isfile) == "function")
local req = (syn and syn.request) or (http and http.request) or http_request or (fluxus and fluxus.request) or request
local dir, pfx = "RivalsSM", "sm_"
if hasC and type(isfolder) == "function" and type(makefolder) == "function" then pcall(function() if not isfolder(dir) then makefolder(dir) end end); if isfolder(dir) then pfx = dir .. "/" end end
local h = table.concat({"raw.githubusercontent", ".com/TexPackSearcher/"})
local tp, px, sky = "https://" .. h, table.concat({"https://", "wsrv", ".nl/?output=png&url="}) .. h, table.concat({"https://", "raw.githubusercontent", ".com/YuriAlwaysOnRL/LegoPack/main/"})

local raw = {
    { i={"18525513345"}, m="id", v="rbxassetid://128891284954593" }, { i={"177266782"}, m="id", v="rbxassetid://107344784680901" },
    { i={"6384899588"}, m="id", v="rbxassetid://117557487340994" }, { i={"16770456156","16492958314"}, m="id", v="rbxassetid://120089981011454" },
    { i={"16530229616","16530229541","16530229695"}, m="id", v="rbxassetid://135097031120155" }, { i={"13854780213","75502723232812"}, m="rm" },
    { i={"17697682466","17733314783","100081814360953","86062306109271","82135261819112","96771526359691","120824068504773","114306049661290","91718252417630","119694504935889"}, m="id", v="rbxassetid://81106462951841" },
    { i={"133917828562858"}, m="cdn", f="load1.png", u=tp.."sturdy-octo-meme/main/citrus-enhanced__37_-removebg-preview.png", b="rbxassetid://133917828562858" },
    { i={"121503061771505"}, m="cdn", f="load2.png", u=tp.."animated-garbanzo/main/image-removebg-preview%20(80).png", b="rbxassetid://121503061771505" },
    { i={"13854780042"}, m="cdn", f="n_logo.png", u=tp.."laughing-enigma/main/image-removebg-preview%20(82).png", b="" },
    { i={"16802957270"}, m="cdn", f="skull.png", u=tp.."studious-broccoli/main/image-removebg-preview%20(83).png", b="rbxassetid://16802957270" },
    { i={"17175092502","17094014569"}, m="cdn", f="streak.png", u=tp.."legendary-giggle/main/image-removebg-preview%20(84).png", b="rbxassetid://17175092502" },
    { i={"77908042044589"}, m="cdn", f="luna.png", u=tp.."super-invention/main/image-removebg-preview%20(85).png", b="rbxassetid://77908042044589" },
    { i={"7658055825"}, m="cdn", f="tex.png", u=tp.."expert-robot/main/image-removebg-preview%20(87).png", b="rbxassetid://12995298072" },
    { i={"106699686969017"}, m="cdn", f="rivalswood.png", u=tp.."fantastic-chainsaw/main/image-removebg-preview%20(86).png", b="rbxassetid://106699686969017" },
    { i={"17860400428","17860673529"}, m="cdn", f="keys.png", u=tp.."studious-spork/main/image-removebg-preview%20(88).png", b="rbxassetid://17860400428" },
    { i={"18185474596"}, m="cdn", f="bag.png", u=tp.."solid-broccoli/main/image-removebg-preview%20(89).png", b="rbxassetid://18185474596" },
    { i={"112615701583145"}, m="cdn", f="recover.png", u=tp.."friendly-octo-meme/main/image-removebg-preview%20(90).png", b="rbxassetid://112615701583145" },
    { i={"14641612286","17619445191"}, m="cdn", f="settings.png", u=tp.."silver-octo-giggle/main/image-removebg-preview%20(91).png", b="rbxassetid://14641612286" },
    { i={"17619445340"}, m="cdn", f="shop.png", u=tp.."fuzzy-rotary-phone/main/image-removebg-preview%20(93).png", b="rbxassetid://17619445340" },
    { i={"14580701813"}, m="cdn", f="target.png", u=tp.."expert-octo-rotary-phone/main/image-removebg-preview%20(95).png", b="rbxassetid://14580701813" },
    { i={"108088064658436"}, m="cdn", f="arena.png", u=px.."turbo-system/main/22543f3c-ee3e-454e-82d8-890157de57e9.jpg", b="rbxassetid://108088064658436" },
    { i={"130876360212411"}, m="cdn", f="block.png", u=tp.."turbo-chainsaw/main/cd685059e2bea390859f64e2f517e4d6-removebg-preview.png", b="rbxassetid://130876360212411" },
    { i={"115188828715635"}, m="cdn", f="ffa1.png", u=px.."glowing-octo-dollop/main/6d40ab4e-f46d-46e1-9fcc-f3224ed1a43c.jpg", b="rbxassetid://115188828715635" },
    { i={"78144981625266"}, m="cdn", f="ffa2.png", u=px.."musical-octo-eureka/main/1f1e34ac-6965-4286-ae28-0d15dbad2678.jpg", b="rbxassetid://78144981625266" },
    { i={"75765063500610"}, m="cdn", f="ffa3.png", u=px.."didactic-robot/main/bd94b99a-2b45-4f40-8af9-202a787e6e34.jpg", b="rbxassetid://75765063500610" },
    { i={"81461991645938"}, m="cdn", f="lvl.png", u=tp.."symmetrical-doodle/main/image-removebg-preview%20(96).png", b="rbxassetid://81461991645938" },
    { i={"13220167337","13188242420","13220167472","13188153054","13188242287"}, m="cdn", f="itembg.png", u=tp.."miniature-disco/main/image-removebg-preview%20-%202026-09-05T161307.594.png", b="" },
    { i={"94935866997293"}, m="cdn", f="rivals_logo.png", u=tp.."legendary-lamp/main/image-removebg-preview%20-%202026-09-05T180849.718.png", b="rbxassetid://94935866997293" },
    { i={"2108482005","14147881792","10196550937"}, m="cdn", f="skybk.png", u=sky.."skybk.png", b="rbxassetid://2108482005" },
    { i={"2108545280","10196550667","14147882149","103020541883227","89972436184102","12261813110"}, m="cdn", f="skydn.png", u=sky.."skydn.png", b="rbxassetid://2108545280" },
    { i={"14147882761","10196550367","2108482231"}, m="cdn", f="skyft.png", u=sky.."skyft.png", b="rbxassetid://2108482231" },
    { i={"14147883091","2108482395","10196550128"}, m="cdn", f="skylf.png", u=sky.."skylf.png", b="rbxassetid://2108482395" },
    { i={"14147882405","2108482542","10196549902","135908632589654","84214501374682","12261809766"}, m="cdn", f="skyrt.png", u=sky.."skyrt.png", b="rbxassetid://2108482542" },
    { i={"14147881297","72960281658487","92138082970751","2108482676","10196567794","12261813678"}, m="cdn", f="skyup.png", u=sky.."skyup.png", b="rbxassetid://2108482676" }
}

local rules, cache, locked, valid = {}, {}, setmetatable({}, { __mode = "k" }), { ImageLabel=true, ImageButton=true, Sound=true, Decal=true, Texture=true, MeshPart=true, Sky=true }
for _, g in ipairs(raw) do for _, id in ipairs(g.i) do rules[id] = g end end
local function getVal(r) return r.m == "rm" and "" or r.m == "id" and r.v or cache[r.f] or r.b end
local function lockProp(o, p) if not locked[o] then locked[o] = true; o:GetPropertyChangedSignal(p):Connect(function() local nr = rules[tostring(o[p]):match("%d+") or ""]; local nv = nr and getVal(nr); if nv ~= nil and o[p] ~= nv then o[p] = nv end end) end end
local skyMap = { SkyboxBk="skybk.png", SkyboxDn="skydn.png", SkyboxFt="skyft.png", SkyboxLf="skylf.png", SkyboxRt="skyrt.png", SkyboxUp="skyup.png" }
local function applySky(s) for p, fn in pairs(skyMap) do local r = rules[s[p]:match("%d+") or ""]; local v = (r and getVal(r)) or cache[fn]; if v and v ~= "" and s[p] ~= v then s[p] = v end end end
local function applyRule(o) pcall(function() local c = o.ClassName; if c == "ImageLabel" or c == "ImageButton" then local r = rules[o.Image:match("%d+") or ""]; local v = r and getVal(r); if v ~= nil and o.Image ~= v then o.Image = v end; if r then lockProp(o, "Image") end elseif c == "Sound" then local r = rules[o.SoundId:match("%d+") or ""]; local v = r and getVal(r); if v ~= nil and o.SoundId ~= v then local pl = o.IsPlaying; o.SoundId = v; if pl then o:Play() end end; if r then lockProp(o, "SoundId") end elseif c == "Decal" or c == "Texture" then local r = rules[o.Texture:match("%d+") or ""]; local v = r and getVal(r); if v ~= nil and o.Texture ~= v then o.Texture = v end elseif c == "MeshPart" then local r = rules[o.TextureID:match("%d+") or ""]; local v = r and getVal(r); if v ~= nil and o.TextureID ~= v then o.TextureID = v end elseif c == "Sky" then applySky(o) end end) end
local function fetch(u) if req then local ok, r = pcall(req, {Url=u, Method="GET"}); if ok and r and (r.Success or r.StatusCode == 200) and r.Body then return r.Body end end; local ok, r = pcall(game.HttpGet, game, u); return ok and r or nil end

local pending, seen, plist = 0, {}, {}
if hasC then
    for _, g in ipairs(raw) do
        if g.m == "cdn" and not seen[g.f] then
            seen[g.f] = true; local path = pfx .. g.f
            if isfile(path) then local ok, a = pcall(getA, path); if ok and a then cache[g.f] = a; table.insert(plist, a) end end
            if not cache[g.f] then
                pending += 1
                task.spawn(function()
                    for _ = 1, 3 do
                        if not isfile(path) then local data = fetch(g.u); if data and #data > 200 and not data:sub(1,15):find("<!DOCTYPE") then pcall(writefile, path, data) end end
                        if isfile(path) then local ok, a = pcall(getA, path); if ok and a then cache[g.f] = a; table.insert(plist, a); break elseif type(delfile) == "function" then pcall(delfile, path) end end
                        task.wait(0.2)
                    end
                    pending -= 1
                end)
            end
        end
    end
end

local function flushAll() if not Lighting:FindFirstChildOfClass("Sky") then Instance.new("Sky", Lighting) end; local b = {}; for _, x in ipairs(game:GetDescendants()) do if valid[x.ClassName] then table.insert(b, x) end end; for _, x in ipairs(b) do applyRule(x) end end
flushAll(); game.DescendantAdded:Connect(applyRule)
task.spawn(function() local t = 0; while pending > 0 and t < 250 do task.wait(0.1); t += 1 end; if #plist > 0 then pcall(function() CP:PreloadAsync(plist) end) end; flushAll(); local p = Players.LocalPlayer or Players.PlayerAdded:Wait(); local pg = p:WaitForChild("PlayerGui"); while task.wait(1.5) do for _, o in ipairs(pg:GetDescendants()) do if valid[o.ClassName] then applyRule(o) end end; local s = Lighting:FindFirstChildOfClass("Sky"); if s then applySky(s) end end end)
