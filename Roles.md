## Implementation
Roles are very simple in Mira API. There are 3 things you need to do to create a custom role:
1. Create a class that inherits from a base game role (like `RoleBehaviour`, `CrewmateRole`, `ImpostorRole`, etc).
2. Implement the `ICustomRole` interface from Mira API.
3. Add the `[RegisterCustomRole]` attribute to the class.

## Example
Below is a custom role class that we've wrote to demonstrate the Role API.
We began by registering the role class using `[RegisterCustomRole]`
```cs
    [RegisterCustomRole]
    public class CustomRole : ImpostorRole, ICustomRole
    {
        public string RoleName => "fortnite killer";
        public string RoleLongDescription => "ok so your objective is to eliminate everyone with your fortnite tactical shotgun, good luck";
        public string RoleDescription => RoleLongDescription;
        public Color RoleColor => Palette.Orange;
        public ModdedRoleTeams Team => ModdedRoleTeams.Impostor;
        public LoadableAsset<Sprite> OptionsScreenshot => MiraAssets.Banner;

        [ModdedNumberOption("Testing level", min: 3, max: 9, roleType: typeof(CustomRole))] public float testingLevel { get; set; } = 4;

    }
```