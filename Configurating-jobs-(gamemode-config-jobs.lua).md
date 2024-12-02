You can create custom jobs in "**roleplay**" gamemode

### Example of **job**

```
TEAM_ADMIN = RP.Util.AddJob('Admin', { -- 'Admin' = Display name.
	Color = Color(20, 150, 20, 255), -- Job color.
	jobID = 'admin', -- ID for find Job.
	salary = 10, -- Salary.
        PlayerSpawn = function(ply) -- Function will be executed on player spawn, ply = player.
		ply:SetArmor(100) -- Set armor on spawn.
	end,
        max = -1, -- Limit for players.
        vote = false, -- Players must vote whether the player will take this job.
        requirement = function(ply) if ply:IsSuperAdmin() then return true else return false end, -- Will be executed when someone tried to take this job, if function returns true player can take job, if returns false player cant take job.
        weapons = {'gmod_toolgun'}, -- Will be given after player spawn.
        models = {'some_model'}, -- Player model
        license = {), -- Player will got this licenses
        canBeDemoted = false, -- Can other players demote this job.
})
```