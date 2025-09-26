# Kskssks
-- Sistema: Até 4 trabalhos ao mesmo tempo, progredindo enquanto o jogador está parado

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

-- Lista de trabalhos disponíveis
local AvailableJobs = {"Caixa", "Pizzaiolo", "Lixeiro", "Jardineiro"}

-- Estrutura para guardar trabalhos ativos e progresso
local playerJobs = {}

-- Função para adicionar um trabalho
local function AddJob(player, jobName)
    if not table.find(AvailableJobs, jobName) then return false, "Trabalho inválido" end
    playerJobs[player.UserId] = playerJobs[player.UserId] or {}
    if #playerJobs[player.UserId] >= 4 then return false, "Máximo de 4 trabalhos!" end
    for _, job in ipairs(playerJobs[player.UserId]) do
        if job.name == jobName then return false, "Já está fazendo esse trabalho!" end
    end
    table.insert(playerJobs[player.UserId], {name = jobName, progress = 0, done = false})
    return true, "Trabalho iniciado: "..jobName
end

-- Função para atualizar o progresso dos trabalhos
local function UpdateJobs()
    for _, player in ipairs(Players:GetPlayers()) do
        local jobs = playerJobs[player.UserId]
        if jobs then
            for _, job in ipairs(jobs) do
                if not job.done then
                    job.progress = job.progress + math.random(1,3) -- Progresso aleatório
                    if job.progress >= 100 then
                        job.progress = 100
                        job.done = true
                        -- Aqui poderia premiar o jogador, adicionar dinheiro, etc
                        print(player.Name.." terminou o trabalho: "..job.name)
                    end
                end
            end
        end
    end
end

-- Loop para atualizar trabalhos enquanto o player está parado
RunService.Heartbeat:Connect(function()
    UpdateJobs()
end)

-- Comandos de chat para testes
Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(msg)
        local args = string.split(msg, " ")
        if args[1] == "!trabalho" and args[2] then
            local ok, resp = AddJob(player, args[2])
            player:Kick(resp) -- Troque por aviso na GUI no seu jogo real!
        elseif msg == "!trabalhos" then
            local jobs = playerJobs[player.UserId] or {}
            local txt = ""
            for _, job in ipairs(jobs) do
                txt = txt .. job.name .. ": " .. job.progress .. "%\n"
            end
            player:Kick(txt == "" and "Nenhum trabalho ativo." or txt) -- Troque por GUI!
        end
    end)
end)
