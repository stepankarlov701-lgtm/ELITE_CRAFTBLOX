local url = "https://raw.githubusercontent.com/stepankarlov701-lgtm/ELITE_CRAFTBLOX/main/%D1%82%D0%B5%D0%BA%D1%81%D1%82.txt"

local success, source = pcall(function()
    return game:HttpGet(url)
end)

if not success then
    warn("GitHub download error:", source)
    return
end

if not source or #source == 0 then
    warn("GitHub returned an empty file")
    return
end

print("Downloaded:", #source, "bytes")

local fn, compileError = loadstring(source)

if not fn then
    warn("Lua compile error:", compileError)
    return
end

local ok, runtimeError = pcall(fn)

if not ok then
    warn("Script runtime error:", runtimeError)
end
