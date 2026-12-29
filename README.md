# Maintaining the HumemAI profile

GitHub displays [profile/README.md](profile/README.md) on the [organization overview](https://github.com/humemai). Both logo paths resolve relative to [profile/](profile/).

## Before merging

1. In a signed-out browser window, open the branch’s rendered `profile/README.md` on GitHub. In browser developer tools, emulate `prefers-color-scheme` first as `light`, then as `dark`. Check that the [light logo](profile/humemai-lockup.png) and [dark logo](profile/humemai-lockup-dark.png) load and remain legible on their respective backgrounds.
2. Follow every link under **Software**. Check that the repository is active, the docs lead to current installation instructions, and any package page names the same project. Keep installation steps in the linked project.
