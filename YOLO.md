# YOLO installs

The tool's own defaults: no fixes, no sandbox, at your own risk. Never offered for avoid or unreviewed tools.

- [/bro skill](tools/bro-skill.md): YOLO (your own risk): skips the manual copy.
The README curl one-liner or ./install.sh.
- [100x (100x-engineer-skill)](tools/100x-100x-engineer-skill.md): YOLO (your own risk): skips the checksum and the review.command rule.
git clone https://github.com/DeadInternetStudios/100x-engineer-skill && ./100x-engineer-skill/scripts/install.sh
- [2d-character-sketch (yenceesanjeev)](tools/2d-character-sketch-yenceesanjeev.md): YOLO (your own risk): skips the commit pin, the manual Rhubarb checksum and the WSL-only openvoice rule. Copy the skill folder into %USERPROFILE%\.claude\\skills\\ (or ~/.claude/skills), then let Claude run bash scripts/install-rhubarb.sh and bash scripts/install-openvoice.sh when it asks (SKILL.md:35,149).
- [3D Engineering Video skills (davidalfasunarna)](tools/3d-engineering-video-skills-davidalfasunarna.md): YOLO (your own risk): skips the pinned commit in the skill clone lines and the low credit limit. README: upload the three ZIPs from dist/ in Customize > Skills and connect Higgsfield.
- [3d-video-studio (codewithsiddique-04)](tools/3d-video-studio-codewithsiddique-04.md): YOLO (your own risk): skips the pinned commit, the pinned pip versions and the sandbox. README.md\:39-43\: git clone into ~/.claude/skills/3d-video-studio and bash setup.sh, or let Claude install and run setup for you.
- [@tauri-apps/cli (npm)](tools/tauri-apps-cli-npm.md): YOLO (your own risk): skips the exact pin.
npm install --save-dev @tauri-apps/cli
- [Ace Data Cloud plugin](tools/ace-data-cloud-plugin.md): YOLO (your own risk): skips the key limits and toolset choice, so the model spends credits freely.
Install from the catalog with your general key and all 17 toolsets.
- [advisor-orchestrator-worker skill (awesome-llm-apps)](tools/advisor-orchestrator-worker-skill-awesome-llm-apps.md): YOLO (your own risk): skips the VM.
Copy the skill into your main Claude Code and let workers run with skip-permissions.
- [AE-MCP (ishu86 after-effects-mcp)](tools/ae-mcp-ishu86-after-effects-mcp.md): YOLO (your own risk): skips the pinned commit and lockfile install, the project copy, closing the panel and resetting PlayerDebugMode. README: git clone https://github.com/ishu86/after-effects-mcp.git ; cd after-effects-mcp ; npm install ; npm run build ; scripts\\install-cep.bat , then add node dist/index.js as an MCP server.
- [AG-UI protocol](tools/ag-ui-protocol.md): YOLO (your own risk): skips the version pins and runs the unpinned CopilotKit CLI.
npx create-ag-ui-app my-agent-app
- [AG2](tools/ag2.md): YOLO (your own risk): skips the version pin (gets 1.3.2 from 2026-11-15, unreviewed) and the venv.
pip install ag2[openai]
- [Agent Reach](tools/agent-reach.md): YOLO (your own risk): skips the pin and the channel limit, so it pulls the latest OpenCLI extension unverified.
Install from releases/latest as docs/install.md says and add every channel.
- [Agent Skills for Context Engineering (context-optimization)](tools/agent-skills-for-context-engineering-context-optimization.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add muratcankoylan/Agent-Skills-for-Context-Engineering, then /plugin install context-engineering@context-engineering-marketplace.
- [Agent Wikis MCP](tools/agent-wikis-mcp.md): YOLO (your own risk): skips the version pin.
claude mcp add agentwikis -- npx -y agentwikis-mcp (pulls latest).
- [agent-browser](tools/agent-browser.md): YOLO (your own risk): skips the pin, --ignore-scripts, AGENT_BROWSER_NO_VERSION_CHECK=1, the domain/action/output limits, and the ban on attach modes and plugins.
`npm install -g agent-browser`, then `agent-browser install` (README / agent-browser.dev/installation).
- [agent-meme-forge (lisamsung)](tools/agent-meme-forge-lisamsung.md): YOLO (your own risk): skips the pinned commit, the venv, the explicit endpoint and the imagegen-batch caution. Follow README.md:71-102 (pip install -e '.[dev]', cp -R the skill to ~/.codex-switcher/skills) and let Codex run imagegen-batch and the WeChat upload runbook.
- [agent-screenplay (gmpetrov)](tools/agent-screenplay-gmpetrov.md): YOLO (your own risk): skips the pinned build and the manual MCP entry. Run npx agent-screenplay init (registers unpinned npx -y agent-screenplay mcp at user scope and edits Codex and Cursor configs if present), and npm install -g agent-desktop for desktop-app recordings.
- [agent-sprite-forge (0x0funky)](tools/agent-sprite-forge-0x0funky.md): YOLO (your own risk): skips the single key and the budget cap.
Claude Code on Windows: add the skills folder with all your provider keys set; it spends on any of them with no cap and no question.
- [AgenticSeek](tools/agenticseek.md): YOLO (your own risk): skips Docker, so model-written shell runs as you.
python3 cli.py on the host with WORK_DIR set to your files.
- [agents-video-editing-skills (iamaanahmad)](tools/agents-video-editing-skills-iamaanahmad.md): YOLO (your own risk): skips the pinned commit, the dry run and the permission-prompt and key rules. README: npx agents-video-editing-skills --agent claude --rules
- [Agno](tools/agno.md): YOLO (your own risk): skips telemetry off and the pin.
pip install -U agno with defaults.
- [aipacking (zhouyuechuan2025-ui)](tools/aipacking-zhouyuechuan2025-ui.md): YOLO (your own risk): skips the pinned commit and the git-diff review. Codex: '$skill-installer' from https://github.com/zhouyuechuan2025-ui/aipacking/tree/main/skills/aipacking (docs/AIPACKING.md:10).
- [AiSOC (beenuar/AiSOC)](tools/aisoc-beenuar-aisoc.md): YOLO (your own risk): skips the clone route.
Run the iwr | iex one-liner from the README.
- [aitmpl agents (424 subagent prompts, Claude Code Templates)](tools/aitmpl-agents-424-subagent-prompts-claude-code-templates.md): YOLO (your own risk): skips the read-through and the commit pin.
npx claude-code-templates@latest --agent <category>/<name>
- [aitmpl commands (288 slash commands, Claude Code Templates)](tools/aitmpl-commands-288-slash-commands-claude-code-templates.md): YOLO (your own risk): skips the allowed-tools edit and the commit pin.
npx claude-code-templates@latest --command <category>/<name>
- [aitmpl hooks (65 hook recipes, Claude Code Templates)](tools/aitmpl-hooks-65-hook-recipes-claude-code-templates.md): YOLO (your own risk): skips the read-through, the stdin rewrite and the smart-commit exclusion.
npx claude-code-templates@latest --hook <category>/<name>
- [aitmpl loops (18 /loop recipes, Claude Code Templates)](tools/aitmpl-loops-18-loop-recipes-claude-code-templates.md): YOLO (your own risk): skips the component check.
npx claude-code-templates@latest --loop <category>/<name>
- [aitmpl MCP configs (177 MCP server configs, Claude Code Templates)](tools/aitmpl-mcp-configs-177-mcp-server-configs-claude-code-templa.md): YOLO (your own risk): skips the per-server review, the pin and the token move.
npx claude-code-templates@latest --mcp <category>/<name>
- [aitmpl mods (51 Claude Code mods, Claude Code Templates)](tools/aitmpl-mods-51-claude-code-mods-claude-code-templates.md): YOLO (your own risk): skips validate and the commit pin.
npx claude-code-templates@latest --mod <category>/<name>
- [aitmpl settings (88 settings.json presets, Claude Code Templates)](tools/aitmpl-settings-88-settings-json-presets-claude-code-templat.md): YOLO (your own risk): skips the hand merge and the preset exclusions.
npx claude-code-templates@latest --setting <category>/<name>
- [aitmpl skills (990 skills, Claude Code Templates)](tools/aitmpl-skills-990-skills-claude-code-templates.md): YOLO (your own risk): skips the read-through, the allowed-tools edit and the commit pin.
npx claude-code-templates@latest --skill <category>/<name>
- [algorithmic-art (Anthropic)](tools/algorithmic-art-anthropic.md): YOLO (your own risk): skips copying only the one folder at the reviewed commit.
/plugin marketplace add anthropics/skills, then /plugin install example-skills@anthropic-agent-skills (installs all 12 example skills at HEAD).
- [aliang-knowledge-video (aliangSSS)](tools/aliang-knowledge-video-aliangsss.md): YOLO (your own risk): skips the commit pin, the per-project venv and the lockfile step.
git clone https://github.com/aliangSSS/aliang-knowledge-video && python scripts/new_project.py <dir>
- [Anatomy skill](tools/anatomy-skill.md): YOLO (your own risk): skips the plain clone.
npx skills add wheresryan22/anatomy -g -a claude-code (sends install telemetry to skills.sh unless DISABLE_TELEMETRY=1 is set).
- [angr](tools/angr.md): YOLO (your own risk): skips the version pin (10.0.7 from 2026-11-13, unreviewed) and the venv.
pip install angr
- [animation-styles (deenukhan)](tools/animation-styles-deenukhan.md): YOLO (your own risk): skips the pinned commit and npm ci. SETUP.md\:7-16\: ask Claude to 'Install this skill for me: https://github.com/deenukhan/animation-styles' and let it clone main, npm install and git pull later.
- [Anime.js](tools/anime-js.md): YOLO (your own risk): skips the version pin.
npm install animejs
- [Anthropic TypeScript SDK](tools/anthropic-typescript-sdk.md): YOLO (your own risk): skips the version pin, telemetry off, debug-log and secret-scrubbing steps and the spend limit.
Windows: npm install @anthropic-ai/sdk in your project and call the API with your key and default settings.
- [antialgorithm (creative default-breaker)](tools/antialgorithm-creative-default-breaker.md): YOLO (your own risk): skips the commit pin and the pinned packages.
claude plugin marketplace add mankidev/antialgorithm && claude plugin install antialgorithm@antialgorithm
- [Anyone3D (portrait to rigged Blender head)](tools/anyone3d-portrait-to-rigged-blender-head.md): YOLO (your own risk): skips the commit pin and the Pillow pin.
git clone https://github.com/CharlieDreemur/Anyone3D ~/.claude/skills/anyone3d
- [Apify (API + MCP)](tools/apify-api-mcp.md): YOLO (your own risk): skips telemetry off, the tool allowlist and price checks.
npx @apify/actors-mcp-server with defaults.
- [Apktool](tools/apktool.md): YOLO (your own risk): skips the pinned version.
Download the newest apktool jar and run java -jar apktool.jar.
- [app-3d-video-skill (huypham85)](tools/app-3d-video-skill-huypham85.md): YOLO (your own risk): skips the pinned commit (README.md:27-31 clones main and copies both folders into the skills folder). Same platform limit: no Windows or Android install exists.
- [app-launch-video (renthelautomations)](tools/app-launch-video-renthelautomations.md): YOLO (your own risk): skips the pinned commit, the kept lockfile and the asset checksums. README: git clone https://github.com/renthelautomations/app-launch-video.git ; cp -R app-launch-video/app-launch-video ~/.claude/skills/ , then let Claude run bun install and the fetch scripts.
- [Archify (diagram and explainer skill)](tools/archify-diagram-and-explainer-skill.md): YOLO (your own risk): skips the commit pin and uses the committed zip.
Upload archify.zip from the repo root under Customize > Skills.
- [Aria (Abhinav-murugan1)](tools/aria-abhinav-murugan1.md): YOLO (your own risk): skips the pinned commit and the manual raea install. INSTALL.md:13-16 and 31-34: git clone (main), ./install.ps1 -EngineOnly -Voice (runs irm https://raea.io/install.ps1 | iex, which installs the newest raea and its skills), then /plugin marketplace add Abhinav-murugan1/Aria and /plugin install aria@aria.
- [Arize Phoenix](tools/arize-phoenix.md): YOLO (your own risk): skips telemetry off and the pin.
pip install -U arize-phoenix with the pixel on.
- [Astryx](tools/astryx.md): YOLO (your own risk): skips the pinned version, --ignore-scripts, NO_UPDATE_NOTIFIER=1, the deny rule against global npm, and staying off the hosted MCP and `astryx init --user`.
`npm i -g @astryxdesign/cli` (README), or install the Astryx skill, which tells an agent to run that command when `astryx` is not found (SKILL.md:19).
- [AudioCraft / MusicGen (Meta)](tools/audiocraft-musicgen-meta.md): YOLO (your own risk): skips the venv and the version pin.
python -m pip install -U audiocraft (README.md:20)
- [Aura Autopilot](tools/aura-autopilot.md): YOLO (your own risk): skips sharing off and the sandbox, so harness code runs as you and runs upload.
Install on Windows with defaults.
- [Auto-Editor](tools/auto-editor.md): YOLO (your own risk): skips the firewall block and the review gap; gets the newest release and its skills.
Latest auto-editor-windows-x86_64.exe from the releases page, then npx skills add WyattBlue/auto-editor
- [AutoGen (Microsoft)](tools/autogen-microsoft.md): YOLO (your own risk): skips moving to a maintained fork.
pip install autogen-agentchat and build on it.
- [autoRecording (OrrrGE)](tools/autorecording-orrrge.md): YOLO (your own risk): skips the pinned commit, pinned packages, Python 3.12 extraction filter and the key rule. README: git clone into ~/.claude/skills/autoDemoRecordingSkill, then python3 scripts/demo_env.py setup --models --kokoro
- [Awesome DESIGN.md (VoltAgent)](tools/awesome-design-md-voltagent.md): YOLO (your own risk): skips the commit pin.
Download the DESIGN.md from the main branch (newer files are not reviewed).
- [awesome-ai-reverse-engineering (zhuyansen)](tools/awesome-ai-reverse-engineering-zhuyansen.md): YOLO (your own risk): skips ignoring the list's third-party grades. Trust an entry's SAFE badge (README.md:5, agentskillshub.top) and install the listed tool without a wiki review.
- [awesome-claude-video-skills (curated list)](tools/awesome-claude-video-skills-curated-list.md): YOLO (your own risk): skips ignoring the list's third-party SAFE grades. Trust an entry's SAFE badge and run its quoted one-line installer straight from the README (e.g. README.md:334,383) without a wiki review.
- [awesome-gamedev-agent-skills](tools/awesome-gamedev-agent-skills.md): YOLO (your own risk): skips the commit pin and saying no to the npx tools.
claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills then claude plugin install gamedev@awesome-gamedev-agent-skills (all 80 skills, HEAD; README lines 96-108).
- [awesome-llm-apps (Shubhamsaboo)](tools/awesome-llm-apps-shubhamsaboo.md): YOLO (your own risk): skips the commit pin, --ignore-scripts and the settings removal.
git clone https://github.com/Shubhamsaboo/awesome-llm-apps
- [awesome-llm-apps agent skills (7 of 8: commit-archaeologist, scope-creep-detector, project-graveyard, dependency-doctor, first-reader, thinking-out-loud, self-improving-agent-skills)](tools/awesome-llm-apps-agent-skills-7-of-8-commit-archaeologist-sc.md): YOLO (your own risk): skips the commit pin.
The registry's npx skills add install (latest commit).
- [awesome-reverse-engineering (morluto)](tools/awesome-reverse-engineering-morluto.md): YOLO (your own risk): skips the no-run rule: in a throwaway venv, python -m pip install -r examples/resource-intake/requirements.txt then python examples/resource-intake/verify.py (needs Node and JDK 17; downloads hash-checked jars and hermes compilers).
- [Ayrshare Claude plugin + MCP](tools/ayrshare-claude-plugin-mcp.md): YOLO (your own risk): skips the env-var key.
Run /ayrshare:setup (key stored in plaintext in settings.json).
- [Bang Motion](tools/bang-motion.md): YOLO (your own risk): skips the exact puppeteer pin.
npm i puppeteer (floats within ^25).
- [Bark (Suno)](tools/bark-suno.md): YOLO (your own risk): skips the pin and the venv.
pip install git+https://github.com/suno-ai/bark.git.
- [Basic Memory](tools/basic-memory.md): YOLO (your own risk): skips the pin and both switches, so it sends analytics and upgrades itself to prereleases.
uvx basic-memory mcp with defaults.
- [BepInEx](tools/bepinex.md): YOLO (your own risk): skips the game-folder backup and uses the 6.x bleeding-edge build (6.0.0-pre.2 or nightly), unreviewed.
Unzip the 6.x build for your game type into the game folder.
- [Blast Radius (Anthropic example mod)](tools/blast-radius-anthropic-example-mod.md): YOLO (your own risk): skips the commit pin and the throwaway-project test.
Install from the repo HEAD as in mods/README.md.
- [Blender skills (EL4CTEO)](tools/blender-skills-el4cteo.md): YOLO (your own risk): skips the commit pin, project scope and permission prompts.
Run install\\install.ps1 with no options (user-wide) from the latest main.
- [blender-anything (phone video to Blender room)](tools/blender-anything-phone-video-to-blender-room.md): YOLO (your own risk): skips the commit pin and the dependency pins.
/plugin marketplace add TiElixir/blender-anything
- [Blockbench (JannisX11)](tools/blockbench-jannisx11.md): YOLO (your own risk): skips the plugin restriction.
Installer from blockbench.net, any plugins.
- [blueprint-animation (moguzbulbul)](tools/blueprint-animation-moguzbulbul.md): YOLO (your own risk): skips the pinned commit and your own build: download blueprint-animation.zip v1.3.1 from the repo's Releases (README.md:49) and upload it in Customize > Skills.
- [brand-guidelines (Anthropic)](tools/brand-guidelines-anthropic.md): YOLO (your own risk): skips copying only the one folder at the reviewed commit.
/plugin marketplace add anthropics/skills, then /plugin install example-skills@anthropic-agent-skills (installs all 12 example skills at HEAD, .claude-plugin/marketplace.json).
- [brief2mp4 (qualixar)](tools/brief2mp4-qualixar.md): YOLO (your own risk): skips the pinned commit, the pinned hyperframes and leaving out brief2motion. In Claude Code: /plugin marketplace add qualixar/brief2mp4 then /plugin install brief2mp4@brief2mp4 (also installs brief2motion), or run install.ps1 -InstallTools to let winget install Node, ffmpeg and Git.
- [Browser Use](tools/browser-use.md): YOLO (your own risk): skips the version pin, the telemetry switch and the separate profile.
Windows: uv add browser-use with defaults in your normal browser; telemetry stays on and the agent can act on every site you are signed in to.
- [Bubblewrap](tools/bubblewrap.md): YOLO (your own risk): skips the exact pin, the lockfile install, the checked JDK/SDK downloads (you get the unchecked 32-bit JDK on Windows) and the Gradle checksum. npm i -g @bubblewrap/cli, then bubblewrap init --manifest https://<your-site>/manifest.json and accept the downloads, then bubblewrap build (README).
- [Bubblewrap terminal backend (official Hermes)](tools/bubblewrap-terminal-backend-official-hermes.md): YOLO (your own risk): skips the reviewed-pin install and the no-network profile (keeps host network on).
hermes plugins install NousResearch/hermes-official-plugins#bubblewrap; hermes config set terminal.backend bubblewrap
- [Cache Tax](tools/cache-tax.md): YOLO (your own risk): skips the pin and Auto keepwarm off, so pings spend usage after every cold write.
Install from the marketplace with defaults.
- [CADCraft](tools/cadcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/cadcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [Cal.diy](tools/cal-diy.md): YOLO (your own risk): skips the telemetry switch.
The repo's Docker setup with the default .env (telemetry on).
- [Camera Controls (three.js)](tools/camera-controls-three-js.md): YOLO (your own risk): skips the version pin.
npm install camera-controls
- [Camofox browser server (camofox-browser)](tools/camofox-browser-server-camofox-browser.md): YOLO (your own risk): skips the bind, key and crash-report switch, so port 9377 is open on your network.
npm start with defaults.
- [canvas-design (Anthropic)](tools/canvas-design-anthropic.md): YOLO (your own risk): skips copying only the one folder at the reviewed commit.
/plugin marketplace add anthropics/skills, then /plugin install example-skills@anthropic-agent-skills (installs all 12 example skills at HEAD).
- [canvas-sketch](tools/canvas-sketch.md): YOLO (your own risk): skips the version pin and project-folder containment.
npm install -g canvas-sketch-cli
- [Cap](tools/cap.md): YOLO (your own risk): skips the --dry-run preview.
The CLI curl|sh one-liner from https://cap.so/docs/installation.
- [career-ops](tools/career-ops.md): YOLO (your own risk): skips the pinned checkout, the lockfile and the update no. Claude Code: /plugin marketplace add career-ops-hq/career-ops then /plugin install career-ops@career-ops (README); the SessionStart hook then npm-installs floating ^ versions whenever they change, and you may accept updates.
- [cargo-audit (RustSec)](tools/cargo-audit-rustsec.md): YOLO (your own risk): skips the version pin and --locked.
cargo install cargo-audit
- [cargo-deny](tools/cargo-deny.md): YOLO (your own risk): skips pinning Cargo.lock during the check, skips pinning the config file, and allows a bare cargo deny fetch that also downloads std-replacement-data into %TEMP%.
cargo install cargo-deny --version 0.22.3 --locked
cargo deny check
- [cargo-llvm-cov](tools/cargo-llvm-cov.md): YOLO (your own risk): skips the version pin: cargo install cargo-llvm-cov and let it set up llvm-tools-preview with CARGO_LLVM_COV_SETUP=yes.
- [cargo-machete](tools/cargo-machete.md): YOLO (your own risk): skips the version pin and lockfile: cargo install cargo-machete, then cargo machete --fix straight away.
- [cargo-nextest](tools/cargo-nextest.md): YOLO (your own risk): skips removing the built-in self-updater (and its TLS / aws-lc native build).
cargo install cargo-nextest --version 0.9.152 --locked
cargo nextest run --locked --workspace
- [cartoon-shorts-skill (Matteoikarieth96)](tools/cartoon-shorts-skill-matteoikarieth96.md): YOLO (your own risk): skips the pinned commit and local voices: clone the latest main and put your OpenAI key in .env as .env.example shows.
- [cartoon-skill (artemiimillier)](tools/cartoon-skill-artemiimillier.md): YOLO (your own risk): skips the separate project, key caps and script skips: copy the skill into %USERPROFILE%\.claude\\skills\\ and follow the README setup.
- [caveman](tools/caveman.md): YOLO (your own risk): skips the pin, telemetry off and the setup ban.
curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/v4.1.0/install.sh | bash and run /caveman-setup.
- [cc-arcade (terminal games mod)](tools/cc-arcade-terminal-games-mod.md): YOLO (your own risk): skips validate and the commit pin.
npx claude-code-templates@latest --mod games/cc-arcade
- [chatgpt-gif-cinema (antropos17)](tools/chatgpt-gif-cinema-antropos17.md): YOLO (your own risk): skips the pinned commit and key cap: download the skill 0.4.3 release ZIP and use your main OpenAI key.
- [Chatterbox (Resemble AI)](tools/chatterbox-resemble-ai.md): YOLO (your own risk): skips the venv and version pin.
pip install chatterbox-tts into your main Python.
- [Chatwoot](tools/chatwoot.md): YOLO (your own risk): skips the telemetry check.
Same Docker steps with the template defaults apart from the passwords.
- [chorono-editor (codie1982)](tools/chorono-editor-codie1982.md): YOLO (your own risk): skips the commit pin and the 127.0.0.1 start command.
git clone https://github.com/codie1982/chorono-editor.git
npm install
npm run dev
- [Chrome DevTools MCP (Google)](tools/chrome-devtools-mcp-google.md): YOLO (your own risk): skips the stats, CrUX and update-check opt-outs, the isolated profile and the pin.
claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
- [cinecode (zakariaf)](tools/cinecode-zakariaf.md): YOLO (your own risk): skips the pinned commit and lockfile install: add it as a Claude Code plugin from main and let cinecode setup run npm install.
- [cinematic-skill (Moh4696)](tools/cinematic-skill-moh4696.md): YOLO (your own risk): skips the pinned commit, copy install and version pins: curl -fsSL https://raw.githubusercontent.com/Moh4696/cinematic-skill/main/install.sh | bash, then pip install -r requirements.txt.
- [cinematic-video-skill (mylxsw)](tools/cinematic-video-skill-mylxsw.md): YOLO (your own risk): skips the pinned commit and exact versions: copy main into .claude/skills and let setup.sh run npm i with the ^ ranges.
- [cinetic](tools/cinetic.md): YOLO (your own risk): skips the commit pin and the manual copy.
/plugin marketplace add Leonxlnx/cinetic then /plugin install cinetic@cinetic, or npx skills add Leonxlnx/cinetic#v1.5.1 (docs/setup.md; HEAD or the tag, not the reviewed commit).
- [Claude Animated Shorts (cartoon-3d-short)](tools/claude-animated-shorts-cartoon-3d-short.md): YOLO (your own risk): skips the edits and the private references rule.
Copy the folder as is.
- [Claude Code Game Studios](tools/claude-code-game-studios.md): YOLO (your own risk): skips the commit pin and the update-check opt-out.
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game and run /start at HEAD (README), daily update check on.
- [Claude Code Mods (official feature)](tools/claude-code-mods-official-feature.md): YOLO (your own risk): skips validate and the pin.
Install any mod Claude writes or a marketplace offers.
- [Claude Code Templates (aitmpl.com catalog + claude-code-templates CLI)](tools/claude-code-templates-aitmpl-com-catalog-claude-code-templat.md): YOLO (your own risk): skips the tracking opt-out and the commit pin.
npx claude-code-templates@latest --agent <category/name> (or --command, --mcp, --setting, --hook, --skill, --mod, --loop, --plugin).
- [Claude in Chrome](tools/claude-in-chrome.md): YOLO (your own risk): skips per-action approval.
'Automatically approve' mode in your main Chrome profile.
- [Claude Quickstarts](tools/claude-quickstarts.md): YOLO (your own risk): skips the commit pin, Docker isolation, the no-extra-mounts rule, and skipping Managed Agents and macOS-native samples.
Clone https://github.com/anthropics/claude-quickstarts and follow each sample's README, including the `docker run` that mounts `$HOME/.anthropic` (computer-use-demo/README.md:51-58).
- [Claude Security plugin (Anthropic)](tools/claude-security-plugin-anthropic.md): YOLO (your own risk): skips live_view off, the traffic setting and the trusted-repo rule.
/plugin install claude-security@claude-plugins-official with defaults, and add the Action to any repo.
- [Claude Skins](tools/claude-skins.md): YOLO (your own risk): skips the commit pin and following the update toast.
/plugin marketplace add hellosverre/claude-skins then /plugin install skins@hellosverre-mods (README) at HEAD. Still skip the mod-store.
- [Claude Video Studio (erimburak)](tools/claude-video-studio-erimburak.md): YOLO (your own risk): skips the pin and the own-videos-only rule.
git clone https://github.com/erimburak/claude-video-studio and add any folder in Settings.
- [claude-3d-animated-shorts (thuann-vn)](tools/claude-3d-animated-shorts-thuann-vn.md): YOLO (your own risk): skips the commit pin.
git clone https://github.com/thuann-vn/claude-3d-animated-shorts %USERPROFILE%\.claude\\skills\\claude-3d-animated-shorts, then scripts/fetch-assets.sh and npm install in engine/
- [claude-after-effects-skill (AnmolChandiok)](tools/claude-after-effects-skill-anmolchandiok.md): YOLO (your own risk): skips the pinned commit and the scripting toggle: /plugin marketplace add AnmolChandiok/claude-after-effects-skill and leave AE's script network setting on.
- [claude-animated-documentary-skill (generalizingai)](tools/claude-animated-documentary-skill-generalizingai.md): YOLO (your own risk): skips the pinned commit and lockfile install: clone main and run npm install as SKILL.md says.
- [claude-animation-skills (artemnovitckii)](tools/claude-animation-skills-artemnovitckii.md): YOLO (your own risk): skips the commit pin and the 127.0.0.1 change.
Windows (WSL2): ./install.sh && ./setup.sh --voice; the render server listens on all interfaces with no ../ check.
- [claude-code-mods (hamzafer)](tools/claude-code-mods-hamzafer.md): YOLO (your own risk): skips the pin and the mod filter.
npx claude-code-mods@latest and pick any mods.
- [claude-code-video-studio (lewislf)](tools/claude-code-video-studio-lewislf.md): YOLO (your own risk): skips the pinned commit and the telemetry switch-off: install the plugin from main and let HyperFrames run with its defaults.
- [claude-code-video-toolkit](tools/claude-code-video-toolkit.md): YOLO (your own risk): skips R2 and the patch, so your voice, photo and video inputs go to public hosts.
Clone and run as the README says.
- [claude-content-skills (Ootto)](tools/claude-content-skills-ootto.md): YOLO (your own risk): skips the skill filter, so the agent follows a live remote installer and wires 24/7 auto-replies.
bash install.sh from the repo.
- [claude-eyes (moritzkremb)](tools/claude-eyes-moritzkremb.md): YOLO (your own risk): skips the commit pin and the SKILL.md section 0 edit, so the agent installs and updates it without asking.
uv tool install git+https://github.com/moritzkremb/claude-eyes && eyes setup --fix && eyes install-skill
- [claude-figma-stack (Ootto)](tools/claude-figma-stack-ootto.md): YOLO (your own risk): skips the private repo, seed and empty default, so it auto-DMs everyone and publishes commenter IDs.
Fork publicly and enable the Action as the README says.
- [claude-instagram-autopilot (Ootto)](tools/claude-instagram-autopilot-ootto.md): YOLO (your own risk): skips the pin, tool limit and narrow commit, so a skip-permissions agent runs with your keys in CI.
Fork and add the secrets as the README says.
- [claude-mem](tools/claude-mem.md): YOLO (your own risk): skips the Bun/uv pre-install, the version pin and the telemetry opt-out.
Claude Code: /plugin marketplace add thedotmack/claude-mem, then /plugin install claude-mem; setup pipes the Bun and uv installers into PowerShell and analytics stay on.
- [claude-reflect](tools/claude-reflect.md): YOLO (your own risk): skips the pin and the review, so every queued learning is applied.
Install from the marketplace and use Apply all.
- [claude-remotion-skill (cmak34)](tools/claude-remotion-skill-cmak34.md): YOLO (your own risk): skips the pinned commit and exact versions: copy main into your skills folder and npm install the template as shipped.
- [claude-seo (AgriciDaniel)](tools/claude-seo-agricidaniel.md): YOLO (your own risk): skips the pin and scope limit.
Run the curl install script and grant Indexing.
- [claude-stickman-shorts (SyedBahjat)](tools/claude-stickman-shorts-syedbahjat.md): YOLO (your own risk): skips the pinned commit, lockfile and version pins: /plugin install stickman-shorts@claude-stickman-shorts, npm install and pip install -r requirements.txt.
- [claude-video-effects (Vibha-Ramprakash)](tools/claude-video-effects-vibha-ramprakash.md): YOLO (your own risk): skips the pinned commit and date-bounded install: clone main into ~/.claude/skills/effects and let the skill install what it wants.
- [claude-video-kit (runesleo)](tools/claude-video-kit-runesleo.md): YOLO (your own risk): skips the pinned commit, pinned Python packages and local narration. In Claude Code: /plugin marketplace add runesleo/x-reader then /plugin install video-explainer-kit@runesleo (or npx skills add runesleo/claude-video-kit --skill video-explainer), clone the repo for rendering, npm ci --prefix remotion, pip install -r scripts/requirements.txt, and use the default CosyVoice backend with your DASHSCOPE_API_KEY.
- [claude-video-watch (marques-hue)](tools/claude-video-watch-marques-hue.md): YOLO (your own risk): skips the pin, project scope and the Anthropic-only provider.
npx skills add marques-hue/claude-video-watch (README) with VIDEO_PROVIDER=gemini.
- [claude-virality-skill (Ootto)](tools/claude-virality-skill-ootto.md): YOLO (your own risk): skips the commit pin.
git clone https://github.com/Ootto-AI/claude-virality-skill && copy claude-virality-skill\\virality to %USERPROFILE%\.claude\\skills\\ (follows main).
- [claudeweaver (statico)](tools/claudeweaver-statico.md): YOLO (your own risk): skips the commit pin.
npx skills add statico/claudeweaver (README.md:20)
- [Claudian (Claude Code inside Obsidian)](tools/claudian-claude-code-inside-obsidian.md): YOLO (your own risk): skips Manual mode.
Install from the release and keep the default Auto mode.
- [clayducation (jjietay)](tools/clayducation-jjietay.md): YOLO (your own risk): skips the container, the commit pin and the uv pre-install.
In WSL or Linux run npx clayducation (README.md:80) and accept its setup.
- [ClipIt (shasshhaank)](tools/clipit-shasshhaank.md): YOLO (your own risk): skips the pinned commit and date-bounded install: /plugin install clipit from the repo marketplace and let install.sh fetch the latest packages.
- [ClipUGC CLI (clipugc)](tools/clipugc-cli-clipugc.md): YOLO (your own risk): skips the version pin and env-var key: npm install -g clipugc, clipugc auth login, /plugin marketplace add clipugc/ClipUGC-CLI.
- [Cloudflare Pages](tools/cloudflare-pages.md): YOLO (your own risk): skips single-repo GitHub access, the pinned project-local Wrangler, telemetry off and the No to the skills prompt.
Connect GitHub with "All repositories"; `npm i -g wrangler` and accept its prompts.
- [Cloudflare security-audit-skill](tools/cloudflare-security-audit-skill.md): YOLO (your own risk): skips the commit pin and the sandbox.
npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit --global
- [Code Review (Anthropic plugin)](tools/code-review-anthropic-plugin.md): YOLO (your own risk): skips leaving --comment off.
/code-review --comment (posts its review on the PR).
- [Code Simplifier (Anthropic plugin)](tools/code-simplifier-anthropic-plugin.md): YOLO (your own risk): skips the branch and diff check.
/plugin install code-simplifier@claude-plugins-official, run it on your working tree.
- [code-cartoon (famfamfam)](tools/code-cartoon-famfamfam.md): YOLO (your own risk): skips the pinned commit, the venv and the key limits. README: claude plugin marketplace add famfamfam/code-cartoon then claude plugin install code-cartoon@famfamfam, pip install numpy scipy pillow piper-tts, and put any Cloudflare, fal or OpenAI-compatible keys in keys.env.
- [codebase-memory-mcp (DeusData)](tools/codebase-memory-mcp-deusdata.md): YOLO (your own risk): skips reading the script, the hook check and the no-self-update rule.
Windows: run the README's one-line installer and keep the hooks it writes; update with its self-update command (latest release).
- [Codex CLI (OpenAI)](tools/codex-cli-openai.md): YOLO (your own risk): skips the version pin and reading the installer.
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex" (README line 25), latest version.
- [Cognee (topoteretes)](tools/cognee-topoteretes.md): YOLO (your own risk): skips telemetry off and the pin.
pip install cognee with defaults.
- [ComfyUI](tools/comfyui.md): YOLO (your own risk): skips the v0.43.0 pin and the no-custom-nodes rule.
Comfy Desktop from https://www.comfy.org/download (README; the Desktop app itself was not reviewed) with any custom nodes you like.
- [Composio](tools/composio.md): YOLO (your own risk): skips the version pin, the telemetry switch and the narrow-scopes rule.
Windows: curl | sh CLI install from the README, connect apps with default scopes; telemetry stays on.
- [Context Mode (local Engine plugin)](tools/context-mode-local-engine-plugin.md): YOLO (your own risk): skips the pin and the approval rule.
Install from main and allow ctx_execute always.
- [Context7 (Upstash)](tools/context7-upstash.md): YOLO (your own risk): skips the version pin and the telemetry switch.
claude mcp add context7 -- npx -y @upstash/context7-mcp
- [cool-particles and fun-isometric skills (kelvinkn17)](tools/cool-particles-and-fun-isometric-skills-kelvinkn17.md): YOLO (your own risk): skips the pin, the Playwright 1.65.3 pre-install and the no-site rule.
npx skills add kelvinkn17/skills@cool-particles and npx skills add kelvinkn17/skills@fun-isometric.
- [coolray-video-qc (ShakeJ)](tools/coolray-video-qc-shakej.md): YOLO (your own risk): skips the pinned release, the test folder and the Windows python3/py fix. git clone https://github.com/ShakeJ/coolray-video-qc (moving main branch) and copy it to ~/.claude/skills/coolray-video-qc with the README one-liner (README.md:79).
- [CopilotKit](tools/copilotkit.md): YOLO (your own risk): skips the version pins and the telemetry switch.
Windows: npx copilotkit@latest and default npm install; telemetry to telemetry.copilotkit.ai stays on.
- [Coqui TTS](tools/coqui-tts.md): YOLO (your own risk): skips the venv and pin.
pip install TTS.
- [Craft Anything (ArtCraft workbench)](tools/craft-anything-artcraft-workbench.md): YOLO (your own risk): skips Auto mode off.
Let builds run in Auto mode with default approvals.
- [create-tauri-app](tools/create-tauri-app.md): YOLO (your own risk): skips the version pin and --locked.
cargo install create-tauri-app
- [creator-generalist (codepawl)](tools/creator-generalist-codepawl.md): YOLO (your own risk): skips the commit pin, the local marketplace and the per-tool no answers.
/plugin marketplace add codepawl/creator-generalist
/plugin install <name>@creator-generalist (each of the five plugins)
- [CrewAI](tools/crewai.md): YOLO (your own risk): skips the version pin and the telemetry switch.
Windows: uv curl | sh installer then uv tool install crewai (README); anonymous telemetry stays on.
- [css.gg (current restricted license)](tools/css-gg-current-restricted-license.md): YOLO (your own risk): skips the 2.1.1 pin.
Install latest and use it commercially against its licence.
- [Cua Spaces plugin](tools/cua-spaces-plugin.md): YOLO (your own risk): skips reading the installer and the telemetry opt-out.
Hermes: curl -fsSL https://cua.ai/install.sh | sh, cua auth login, then hermes plugins install https://github.com/trycua/hermes-cua-spaces.
- [cut-on-the-one](tools/cut-on-the-one.md): YOLO (your own risk): skips the pinned commit: git clone https://github.com/fangdididi/cut-on-the-one ~/.claude/skills/cut-on-the-one.
- [DeckCraft](tools/deckcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/deckcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [DeepEval (Confident AI)](tools/deepeval-confident-ai.md): YOLO (your own risk): skips the version pin and the telemetry opt-out.
Windows: pip install deepeval; PostHog usage events stay on.
- [DeepFilterNet](tools/deepfilternet.md): YOLO (your own risk): skips the venv, torch 2.6 and the pin.
pip install deepfilternet and run the demo installer.
- [DeepSeek Harness (dsh)](tools/deepseek-harness-dsh.md): YOLO (your own risk): skips the VM and approvals.
npx @deepseek-ai/dsh web on your main account with Creator Mode on.
- [Demucs (htdemucs)](tools/demucs-htdemucs.md): YOLO (your own risk): skips the virtual environment and the exact pin (the built-in-models-only rule still applies).
`pip install demucs`
- [DesignCraft](tools/designcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/designcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [Diagram Design](tools/diagram-design.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add cathrynlavery/diagram-design, then /plugin install diagram-design@diagram-design (README lines 60-61), with marketplace auto-update on as the README suggests (lines 66-71): new versions install without a review.
- [Diffusion Policy](tools/diffusion-policy.md): YOLO (your own risk): skips offline logging and the own-checkpoints rule.
Clone, log to wandb and run the downloaded pretrained checkpoints.
- [dnSpy / dnSpyEx](tools/dnspy-dnspyex.md): YOLO (your own risk): skips the pinned release and the update-check switch.
Windows: latest dnSpyEx release zip; startup update check stays on.
- [doc-coauthoring (Anthropic)](tools/doc-coauthoring-anthropic.md): YOLO (your own risk): skips copying only the one folder at the reviewed commit.
/plugin marketplace add anthropics/skills, then /plugin install example-skills@anthropic-agent-skills (installs all 12 example skills at HEAD, .claude-plugin/marketplace.json).
- [dramacanvas-ai-filmmaking-mcp (echoD886)](tools/dramacanvas-ai-filmmaking-mcp-echod886.md): YOLO (your own risk): skips the env-var header: run configs/claude-code.sh as written, which stores the raw key in your Claude config.
- [DroidPod (Android phone as MCP server)](tools/droidpod-android-phone-as-mcp-server.md): YOLO (your own risk): skips Tailnet Only, the update switches and the spare phone.
Install the APK, keep Public Funnel and grant control access.
- [dsh-superagent (deepseek-ai/dsh-superagent-prototype)](tools/dsh-superagent-deepseek-ai-dsh-superagent-prototype.md): YOLO (your own risk): skips the test repo and observe mode.
Point it at real repos in auto mode.
- [E2B](tools/e2b.md): YOLO (your own risk): skips the version pin (gets 2.64.0 from 2026-11-13, unreviewed) and the venv.
pip install e2b
- [earshot](tools/earshot.md): YOLO (your own risk): skips the commit pin, the CPU-only torch index and offline mode.
`git clone https://github.com/Leonxlnx/earshot` then `pip install -e ".[mcp]"` and `claude mcp add earshot -- python -m earshot mcp` (still never set GEMINI_API_KEY).
- [ECC (affaan-m/ECC, formerly everything-claude-code)](tools/ecc-affaan-m-ecc-formerly-everything-claude-code.md): YOLO (your own risk): skips the pin, the minimal profile, the LLM-summary switch and the MCP edit.
/plugin marketplace add affaan-m/ECC, then /plugin install ecc@ecc (tracks main; 28 hooks on standard; 328 skills).
- [ecommerce-video-skills (iart-ai)](tools/ecommerce-video-skills-iart-ai.md): YOLO (your own risk): skips the pinned commit and package pins: /plugin marketplace add iart-ai/ecommerce-video-skills, then /plugin install ecommerce-video-skills.
- [EffectCraft](tools/effectcraft.md): YOLO (your own risk): skips copies, backups and manual updates.
Install from getartcraft.com, open your real files and accept in-app updates.
- [effectcraft-motion-skills (kasfulk)](tools/effectcraft-motion-skills-kasfulk.md): YOLO (your own risk): skips every fix: run bin/install from main, which links it into all agent skill folders, and install any effectcraft-cli you find.
- [Element 84 Earth Search (STAC API)](tools/element-84-earth-search-stac-api.md): YOLO (your own risk): skips the venv and the version pin.
pip install pystac-client
- [ElevenLabs agent skills](tools/elevenlabs-agent-skills.md): YOLO (your own risk): skips the key and pin, so the skill runs the latest CLI sign-in.
Install with npx skills add elevenlabs/skills and let it onboard.
- [ElevenLabs connector (Claude directory)](tools/elevenlabs-connector-claude-directory.md): YOLO (your own risk): skips the ask-before-video rule and scope limits.
Connect with every permission and generate freely.
- [Emil Kowalski skills (emil-design-eng, break-ui, mobile-native)](tools/emil-kowalski-skills-emil-design-eng-break-ui-mobile-native.md): YOLO (your own risk): skips the commit pin and folder copy.
npx skills@latest add emilkowalski/skills (README route; sends install telemetry to skills.sh unless DISABLE_TELEMETRY=1 is set).
- [Emscripten (emsdk)](tools/emscripten-emsdk.md): YOLO (your own risk): skips the digest-pinned container.
Local `./emsdk install latest` then `./emsdk activate latest` (emscripten.org).
- [Energy Icons (SVG library and MCP)](tools/energy-icons-svg-library-and-mcp.md): YOLO (your own risk): skips the version pin and uses the hosted MCP.
npm install energy-icons claude mcp add --transport http energy-icons https://energyicons.com/mcp
- [Essentia (MTG)](tools/essentia-mtg.md): YOLO (your own risk): skips the venv and the version pin.
pip install essentia (Linux/WSL2, README.md:23)
- [Eva Icons (Akveo)](tools/eva-icons-akveo.md): YOLO (your own risk): skips the version pin and the static-files-only rule.
npm i eva-icons
- [everything-claude-trading](tools/everything-claude-trading.md): YOLO (your own risk): skips the commit pin and the skills-only copy.
Install the whole repo at HEAD with the README's claude install-skill or plugin route (not confirmed to work), hooks included. Even here, do not add mcp-configs/mcp-servers.json: the two unregistered npm names are a takeover risk, not a setting.
- [explainer-skill (jdrurka)](tools/explainer-skill-jdrurka.md): YOLO (your own risk): skips the pins and env-var key: npx skills add jdrurka/explainer-skill -g -a claude-code, key in a .env file.
- [explainer-video (manoletre)](tools/explainer-video-manoletre.md): YOLO (your own risk): skips the pinned commit and lockfile: clone main into ~/.claude/skills/explainer-video and run every setup script.
- [explainer-video (SpeedPainter)](tools/explainer-video-speedpainter.md): YOLO (your own risk): skips the pin and project scope: npx --yes github:SpeedPainterOrg/explainer-video.
- [extract-taste (ibelick/skills)](tools/extract-taste-ibelick-skills.md): YOLO (your own risk): skips the pinned commit and installs all 14 skills: npx skills add ibelick/skills.
- [F5-TTS (SWivid)](tools/f5-tts-swivid.md): YOLO (your own risk): skips the venv, version pin and the 127.0.0.1 bind.
pip install f5-tts
- [faster-whisper](tools/faster-whisper.md): YOLO (your own risk): skips the virtual environment, the exact pin and offline mode.
`pip install faster-whisper`
- [feathericon (not Feather Icons)](tools/feathericon-not-feather-icons.md): YOLO (your own risk): skips the version pin and --ignore-scripts.
npm install feathericon --save
- [ffmpeg-mcp (yubraaj11)](tools/ffmpeg-mcp-yubraaj11.md): YOLO (your own risk): skips the pinned commit and lockfile, the dedicated output folder and offline model. README: claude mcp add ffmpeg-mcp -- uvx ffmpeg-mcp-studio
- [figma-shaders (official Figma skill)](tools/figma-shaders-official-figma-skill.md): YOLO (your own risk): skips the pinned hand copy and per-write approval.
claude plugin install figma@claude-plugins-official
- [file-search skill (Netresearch)](tools/file-search-skill-netresearch.md): YOLO (your own risk): skips the commit pin and avoiding the unreviewed marketplace repo.
/plugin marketplace add netresearch/claude-code-marketplace, then /plugin install file-search@netresearch-claude-code-marketplace (README lines 47-48), which also adds the hook (runs through uv).
- [Files pane for Claude Code (claude-files-pane)](tools/files-pane-for-claude-code-claude-files-pane.md): YOLO (your own risk): skips the commit pin.
claude plugin marketplace add Marius-Adam/claude-files-pane, then claude plugin install files-pane@marius-adam (README Installation; takes HEAD).
- [Filetree (claude-code-filetree)](tools/filetree-claude-code-filetree.md): YOLO (your own risk): skips the pin, so updates arrive unread.
Install from the marketplace as the README says.
- [FilmCraft](tools/filmcraft.md): YOLO (your own risk): skips copies, backups and manual updates.
Install from getartcraft.com, open your real files and accept in-app updates.
- [final-phase-lite (Jadouminou)](tools/final-phase-lite-jadouminou.md): YOLO (your own risk): skips the deny rules and pin: clone main and say install this for me.
- [find-skills (vercel-labs/skills)](tools/find-skills-vercel-labs-skills.md): YOLO (your own risk): skips the deny and telemetry off.
npx skills add vercel-labs/skills@find-skills -g -y.
- [foleykit (rudqlsdla)](tools/foleykit-rudqlsdla.md): YOLO (your own risk): skips the pin, self-hosted audio and the repo copy of the skill.
pip install "git+https://github.com/rudqlsdla/foleykit", npx shadcn add the site registry files, download skill.zip from the site.
- [Freefall (voice and screen agent)](tools/freefall-voice-and-screen-agent.md): YOLO (your own risk): skips the commit pin, the source build and the dry-run first step.
Install the unsigned Windows MSI from the latest GitHub release and run it live.
- [FreeLLMAPI (tashfeenahmed/freellmapi)](tools/freellmapi-tashfeenahmed-freellmapi.md): YOLO (your own risk): skips the pin and the one-account rule.
curl -fsSL https://freellmapi.co/install.sh | bash on :latest and pool as many keys as you like.
- [FreeToken (FlashML-org/FreeToken)](tools/freetoken-flashml-org-freetoken.md): YOLO (your own risk): skips the pin and the n answers.
Let the launcher run the vendor installers and use the desktop app.
- [Frida](tools/frida.md): YOLO (your own risk): skips the version pin, the venv and the test-device limit.
pip install frida-tools
- [Game-Sound-Effect (Game-Sound-Effect-for-Claude)](tools/game-sound-effect-game-sound-effect-for-claude.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add GhazaGG/Game-Sound-Effect-for-Claude then /plugin install game-sfx@game-sfx (README) at HEAD.
- [gary-pixel-diary (garycaogan)](tools/gary-pixel-diary-garycaogan.md): YOLO (your own risk): skips the date bound and telemetry switch: pip install -e . from main and render with HyperFrames defaults.
- [Gemini API (Google)](tools/gemini-api-google.md): YOLO (your own risk): skips the paid-tier key and spend cap.
Use a free-tier key from Google AI Studio; your prompts and uploads will then be used to improve Google's products.
- [genjutsu (AThevon)](tools/genjutsu-athevon.md): YOLO (your own risk): skips the commit pin (gets v4.2.0, unreviewed) and the global install from the website.
npx skills add https://genjutsu.athevon.dev -g
- [GhidraMCP (LaurieWired)](tools/ghidramcp-lauriewired.md): YOLO (your own risk): skips the commit pin.
claude mcp add ghidra -- uvx --from git+https://github.com/LaurieWired/GhidraMCP ghidra-mcp --ghidra-server http://127.0.0.1:8080/ (README.md:104)
- [GitHub Actions (official actions/*)](tools/github-actions-official-actions.md): YOLO (your own risk): skips the SHA pins and the read-only token.
`uses: actions/checkout@v7` with the repo's default token permissions.
- [GitHub CLI (gh)](tools/github-cli-gh.md): YOLO (your own risk): skips the extension and read-only limits.
winget install --id GitHub.cli, gh auth login, and install extensions as you like.
- [GitHub MCP server (official)](tools/github-mcp-server-official.md): YOLO (your own risk): skips read-only, lockdown and the pin.
Classic all-repo token on :latest with write tools on.
- [GitHub Pages](tools/github-pages.md): YOLO (your own risk): skips the SHA pins and the minimal permissions.
Turn on Pages from a branch in the repo settings, or use the starter workflow with tag versions (actions/deploy-pages@v4).
- [gltfjsx](tools/gltfjsx.md): YOLO (your own risk): skips the folder install and the exact reviewed version.
`npx gltfjsx model.glb` (runs npm latest 6.5.3).
- [godot-mcp (Coding-Solo)](tools/godot-mcp-coding-solo.md): YOLO (your own risk): skips the version pin.
claude mcp add godot -- npx @coding-solo/godot-mcp (README.md:92)
- [Google ADK (adk-python)](tools/google-adk-adk-python.md): YOLO (your own risk): skips the version pin (gets 2.14.1 from 2026-11-12, unreviewed) and the venv.
pip install google-adk
- [Google Fonts](tools/google-fonts.md): YOLO (your own risk): skips self-hosting, so every page load sends the viewer's IP and the page URL to Google.
A stylesheet link tag to fonts.googleapis.com in the page head.
- [GPT Image](tools/gpt-image.md): YOLO (your own risk): skips the separate project and budget, so spend has no cap.
Use your main API key.
- [gpu-io](tools/gpu-io.md): YOLO (your own risk): skips the version pin.
npm install gpu-io
- [Granola (connector)](tools/granola-connector.md): YOLO (your own risk): skips the training opt-out.
Connect as in the Granola docs and leave Settings at the default.
- [Graphiti MCP (Zep)](tools/graphiti-mcp-zep.md): YOLO (your own risk): skips telemetry off and the image pin.
docker compose up with the defaults.
- [Gravity UI Icons](tools/gravity-ui-icons.md): YOLO (your own risk): skips the version pin and --ignore-scripts.
npm install --save-dev @gravity-ui/icons
- [GridCraft](tools/gridcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/gridcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [grill-me (mattpocock/skills)](tools/grill-me-mattpocock-skills.md): YOLO (your own risk): skips copying only the two folders at the reviewed commit; the plugin updates itself from main (README.md:27).
claude plugin install mattpocock-skills@claude-plugins-official (README.md:35).
- [GSAP](tools/gsap.md): YOLO (your own risk): skips the version pin and self-hosting.
npm install gsap
- [gstack](tools/gstack.md): YOLO (your own risk): skips both switches and the CLAUDE.md rule.
Run the README one-liner as written.
- [guiji-marble-video (10291124jcjc-dotcom)](tools/guiji-marble-video-10291124jcjc-dotcom.md): YOLO (your own risk): skips the date bound: python -m pip install -r requirements.txt into your main Python.
- [Habitat Lab (Meta)](tools/habitat-lab-meta.md): YOLO (your own risk): skips the fresh env and the version pin.
conda install habitat-sim withbullet -c conda-forge -c aihabitat && pip install habitat-lab
- [halfsize (YKLovePython)](tools/halfsize-yklovepython.md): YOLO (your own risk): skips the clone and your own FFmpeg: npx halfsize@latest video.mp4 --to 20mb (npm also downloads ffmpeg-static's prebuilt FFmpeg).
- [Hallmark](tools/hallmark.md): YOLO (your own risk): skips the commit pin, the hook opt-out and per-command approval.
npx skills add nutlope/hallmark -g --agent claude-code (README; unpinned third-party installer) or /plugin marketplace add nutlope/hallmark then /plugin install hallmark@hallmark, at HEAD, plus node scripts/install-hook.mjs --global.
- [Handy](tools/handy.md): YOLO (your own risk): skips the v0.9.8 pin and turning update checks off.
winget install cjpais.Handy (README), which gets the latest release, and let it update itself.
- [Headroom (context compression proxy)](tools/headroom-context-compression-proxy.md): YOLO (your own risk): skips the beacon, update-check and offline switches and the version pin.
pip install "headroom-ai[all]" && headroom proxy --port 8787
- [Helicone](tools/helicone.md): YOLO (your own risk): skips changing the default secrets and the localhost-only ports.
git clone https://github.com/Helicone/helicone.git; cd docker; cp .env.example .env; ./helicone-compose.sh helicone up
- [herdr](tools/herdr.md): YOLO (your own risk): skips the SHA-256 check, the ban on piped installers, and turning off background version and manifest checks.
Windows: `powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"` (README.md:45).
- [herk-edit-kit (nateherkai)](tools/herk-edit-kit-nateherkai.md): YOLO (your own risk): skips the commit pin and the ClickUp-demo/paid-API cautions.
git clone https://github.com/nateherkai/herk-edit-kit && cd herk-edit-kit && npm install && npm run setup
- [Hermes Agent (Nous Research)](tools/hermes-agent-nous-research.md): YOLO (your own risk): skips the container, approvals and script read.
iex (irm https://hermes-agent.nousresearch.com/install.ps1) on the local backend.
- [Hermes Wear OS app](tools/hermes-wear-os-app.md): YOLO (your own risk): skips the tailnet-only bind.
Set watchkit host to 0.0.0.0 on your home LAN.
- [hermes-talk](tools/hermes-talk.md): YOLO (your own risk): skips the commit pin.
hermes plugins install TheSmokeDev/hermes-talk --enable (follows main).
- [Hex (anomalyco/hex)](tools/hex-anomalyco-hex.md): YOLO (your own risk): skips the update switch.
Install from releases and let it update itself hourly.
- [Hex-Rays IDA MCP Server (official)](tools/hex-rays-ida-mcp-server-official.md): YOLO (your own risk): skips the installer version pin.
uvx ida-hcli mcp install
- [HibAi-Editing-Studio (HibaBenzahra)](tools/hibai-editing-studio-hibabenzahra.md): YOLO (your own risk): skips the fixes: /plugin marketplace add HibaBenzahra/HibAi-Editing-Studio, then bash scripts/00_setup.sh --install --extras and accept its updates.
- [Hindsight (Hermes memory provider)](tools/hindsight-hermes-memory-provider.md): YOLO (your own risk): skips local mode and the template skip, so every retained turn goes to Hindsight Cloud.
Accept the setup defaults.
- [HookLab (CoolerGit)](tools/hooklab-coolergit.md): YOLO (your own risk): skips the venv, the 127.0.0.1 edit, session-only token and declining the Apify MCP server. Windows: git clone the repo, pip install -r requirements.txt, setx APIFY_TOKEN "<token>", open Claude Code in the folder and use /hooklab <url> and /hooklab-dashboard (dashboard reachable from any device on your Wi-Fi, which can delete library rows).
- [html-to-mp4 (Universaljojo)](tools/html-to-mp4-universaljojo.md): YOLO (your own risk): skips the pin and the local-HTML rule: npm install from template/package.json and record any page.
- [Hugging Face skills (huggingface/skills)](tools/hugging-face-skills-huggingface-skills.md): YOLO (your own risk): skips the pinned pip install, telemetry and update-check opt-outs and the read-only token.
/plugin marketplace add huggingface/skills; /plugin install hf-cli@huggingface/skills; let it run the curl | bash installer.
- [HunyuanVideo-Avatar (Tencent)](tools/hunyuanvideo-avatar-tencent.md): YOLO (your own risk): skips CLI-only, torch 2.6 and the Docker trims.
Run the Gradio demo with its public link and the README's --privileged container.
- [HyperFrames](tools/hyperframes.md): YOLO (your own risk): skips the env vars and pin.
Install latest and let the skill post feedback after every render.
- [hyperframes-video-polish (rocksstarcode)](tools/hyperframes-video-polish-rocksstarcode.md): YOLO (your own risk): skips the pin and telemetry switch: npx skills add rocksstarcode/hyperframes-video-polish.
- [Hypothesi Tauri MCP (mcp-server-tauri)](tools/hypothesi-tauri-mcp-mcp-server-tauri.md): YOLO (your own risk): skips the version pins, the debug-only guard and the [localhost](http://localhost) bind.
npx -y @a1st/aix add mcp tauri --command 'npx @hypothesi/tauri-mcp-server' --user, then cargo add tauri-plugin-mcp-bridge and .plugin(tauri_plugin_mcp_bridge::init())
- [hypr-video-skills (superyhee)](tools/hypr-video-skills-superyhee.md): YOLO (your own risk): skips the pin and the folder rule: npx hypr-video-cli (latest) as SKILL.md says, from anywhere.
- [icm-architect (ICM workspace skill)](tools/icm-architect-icm-workspace-skill.md): YOLO (your own risk): skips the commit pin, the viz.py removal and the git-tracked rule.
git clone https://github.com/RinDig/icm-architect ~/.claude/skills/icm-architect
- [IconPark (ByteDance; archived)](tools/iconpark-bytedance-archived.md): YOLO (your own risk): skips the pin.
Clone the repo and run its build.
- [ida-pro-mcp](tools/ida-pro-mcp.md): YOLO (your own risk): skips unticking the unsafe tools and the config review.
Claude Code: README install with defaults; py_eval and debugger stay on in the GUI plugin.
- [ILSpy](tools/ilspy.md): YOLO (your own risk): skips turning off the update check (it keeps contacting icsharpcode.github.io).
Install the latest ILSpy .msi from the release page and run it.
- [img2threejs](tools/img2threejs.md): YOLO (your own risk): skips the pin and adds the hosted add-ons.
npx --yes img2threejs@latest install then img2 add img2glb --yes.
- [ImHex](tools/imhex.md): YOLO (your own risk): skips the DO_NOT_TRACK switch and the crash-upload check.
Windows: latest installer with defaults; crash-log upload stays on (settings_entries.cpp:755).
- [impeccable](tools/impeccable.md): YOLO (your own risk): skips the Apply switch, so live Apply runs an agent with approvals off.
npx impeccable install with defaults.
- [Instagram Agent skill](tools/instagram-agent-skill.md): YOLO (your own risk): skips the commit pin and installs for your user in every project.
/plugin marketplace add Jakeschincariol/instagram-agent-skill
/plugin install instagram-agent
- [Isaac Lab (NVIDIA)](tools/isaac-lab-nvidia.md): YOLO (your own risk): skips the pinned commit, the lockfile flag, the greetings switch and the Newton-only choice. Windows: the docs' irm https://astral.sh/uv/install.ps1 | iex, clone main, uv run --extra isaacsim isaaclab train --rl_library rsl_rl --task Isaac-Cartpole-Direct (pulls NVIDIA's closed Isaac Sim 6.2 from pypi.nvidia.com).
- [jadx](tools/jadx.md): YOLO (your own risk): skips turning off the update check (the GUI keeps contacting GitHub).
Unzip the latest jadx-gui release and run it.
- [javascript-animation-skills (iart-ai)](tools/javascript-animation-skills-iart-ai.md): YOLO (your own risk): skips the pins: npx skills add iart-ai/javascript-animation-skills (or /plugin marketplace add), then npm i playwright-core.
- [Jev (TypeSafe)](tools/jev-typesafe.md): YOLO (your own risk): skips the pin and the data rule.
Install from the marketplace and send anything.
- [jmdict-simplified + kanjium](tools/jmdict-simplified-kanjium.md): YOLO (your own risk): skips the hash check and commit pin: download the latest jmdict-eng release zip and git clone https://github.com/mifunetoshiro/kanjium (latest), npm install @scriptin/jmdict-simplified-loader.
- [jp-web-design-guardrails](tools/jp-web-design-guardrails.md): YOLO (your own risk): skips the commit pin.
The README one-line plugin command (latest commit, and the repo has no marketplace file).
- [juzu (syydaniel)](tools/juzu-syydaniel.md): YOLO (your own risk): skips --no-npm and the date bound: juzu new runs npm install, and pip install -r scripts/copy/requirements.txt takes the newest numpy and torch.
- [kamiya-codec](tools/kamiya-codec.md): YOLO (your own risk): skips the version pin and integrity check: npm install kamiya-codec (latest).
- [Kanban Motion (Kanban Studios)](tools/kanban-motion-kanban-studios.md): YOLO (your own risk): skips the fixes: /plugin marketplace add 4waiz/kanban-motion, npm install --prefix scripts, uv run with the newest packages, and the Kokoro model download.
- [KanjiVG](tools/kanjivg.md): YOLO (your own risk): skips the SHA-256 check and the parser setting. git clone https://github.com/KanjiVG/kanjivg and point the app at the kanji/ folder (README).
- [Kapso agent skills](tools/kapso-agent-skills.md): YOLO (your own risk): skips the commit pin and folder copy.
npx skills add gokapso/agent-skills (unpinned installer, follows main).
- [karpathy-guidelines (andrej-karpathy-skills)](tools/karpathy-guidelines-andrej-karpathy-skills.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add forrestchang/andrej-karpathy-skills, then /plugin install andrej-karpathy-skills@karpathy-skills (README.md:105-110).
- [keeran.ai skills (kjagsadvisors)](tools/keeran-ai-skills-kjagsadvisors.md): YOLO (your own risk): skips the fixes: paste the repo link into Claude Code and let it set up any skill, npm install, unpinned pip, the referral signup, and launch-video from the newsletter.
- [Kokoro (hexgrad/kokoro)](tools/kokoro-hexgrad-kokoro.md): YOLO (your own risk): skips the virtual environment and the version pin.
pip install kokoro soundfile into your main Python, as the README shows.
- [kokoro-onnx](tools/kokoro-onnx.md): YOLO (your own risk): skips the version pin, the venv and the release-page-only model rule.
pip install kokoro-onnx soundfile, models from any mirror.
- [Kronos (shiyu-coder/Kronos)](tools/kronos-shiyu-coder-kronos.md): YOLO (your own risk): skips the commit pin, the venv and the pickle rule.
git clone the repo and pip install -r requirements.txt
- [LangChain](tools/langchain.md): YOLO (your own risk): skips the version pin (gets 1.5.0 from 2026-11-11, unreviewed) and the venv.
uv add langchain
- [Langfuse](tools/langfuse.md): YOLO (your own risk): skips the version pin, the telemetry switch and localhost binding.
Windows: docker compose up with the repo defaults; self-host telemetry stays on.
- [LangGraph](tools/langgraph.md): YOLO (your own risk): skips the version pin (gets 1.2.22 from 2026-11-14, unreviewed), the venv and the CLI analytics opt-out.
pip install -U langgraph
- [lanshu-animated-architecture-diagram (cclank)](tools/lanshu-animated-architecture-diagram-cclank.md): YOLO (your own risk): skips the pins: clone main and python3 -m pip install -r requirements.txt into your system Python.
- [last30days skill](tools/last30days-skill.md): YOLO (your own risk): skips the pin and the cookie switches, so it reads your browser's X cookies.
Install the latest skill as its README says and run setup with --allow-browser-cookies.
- [lemo-animi (lemomo-ai)](tools/lemo-animi-lemomo-ai.md): YOLO (your own risk): skips the fixes: let the skill run sh setup.sh itself (latest packages, optional model by size check only), npm i -g @openai/codex, any narration text.
- [lemo-opuscar](tools/lemo-opuscar.md): YOLO (your own risk): skips the commit pin and skipping setup.sh.
git clone https://github.com/lemomo-ai/lemo-opuscar.git && cd lemo-opuscar && claude, and run setup.sh as shipped (auto-updates from main).
- [LeRobot (Hugging Face)](tools/lerobot-hugging-face.md): YOLO (your own risk): skips the venv, the version pin and the extras limit.
pip install lerobot (README.md:33)
- [Letta Code (letta-ai)](tools/letta-code-letta-ai.md): YOLO (your own risk): skips telemetry off, update off and local backend.
npm install -g @letta-ai/letta-code on Letta Cloud.
- [LFM2.5-24B-A2B harness adapters (harness-hub LoRAs: hermes, claude-code)](tools/lfm2-5-24b-a2b-harness-adapters-harness-hub-loras-hermes-cla.md): YOLO (your own risk): skips the revision pins, the localhost-only bind and avoiding the card's curl|bash Hermes step.
Follow the model card as written (README.md:86 curl|bash, then llama serve with the latest adapter files).
- [librosa](tools/librosa.md): YOLO (your own risk): skips the virtual environment and the exact pin.
`pip install librosa`
- [LightCraft](tools/lightcraft.md): YOLO (your own risk): skips copies, backups and manual updates.
Install from getartcraft.com, open your real files and accept in-app updates.
- [line-art-animation (JDhruv14)](tools/line-art-animation-jdhruv14.md): YOLO (your own risk): skips the pin and the lockfile: plugin from the default branch and npm install.
- [LiteLLM](tools/litellm.md): YOLO (your own risk): skips the exact version pin and localhost binding.
Windows: pip install litellm (latest); still never 1.82.7/1.82.8.
- [llm-bench-rig (offline Hermes Agent recipe)](tools/llm-bench-rig-offline-hermes-agent-recipe.md): YOLO (your own risk): skips the container-only rule, the commit pin and the pheromone/05 ban.
Run the repo scripts on your machine as the reports describe.
- [LLM4Decompile](tools/llm4decompile.md): YOLO (your own risk): skips the container.
Run the evaluation scripts on the host as the README shows.
- [Logo Design Skill](tools/logo-design-skill.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add kaankiziltug/logo-design-skill then /plugin install logo-design@logo-design-skill (README:49-57; follows main).
- [Lots of Sounds (lotsofsounds)](tools/lots-of-sounds-lotsofsounds.md): YOLO (your own risk): skips the pin.
/plugin marketplace add lotsofsounds/agent-skills and /plugin install lotsofsounds@lotsofsounds.
- [lowpoly-tree-generator (Rand Monster)](tools/lowpoly-tree-generator-rand-monster.md): YOLO (your own risk): skips the commit pin and the exact three-bvh-csg pin.
npm install github:pajama-studio/lowpoly-tree-generator.
- [LTX-Video (Lightricks)](tools/ltx-video-lightricks.md): YOLO (your own risk): skips the commit pin and the enhance_prompt-off rule.
Windows: pip install -e .[inference] from the latest clone and use enhance_prompt; the prompt-enhancer model's remote code runs on your PC.
- [lyric-mv-kit (archerzjp-dev)](tools/lyric-mv-kit-archerzjp-dev.md): YOLO (your own risk): skips the pins and the telemetry switch: bash install.sh, then npx hyperframes (latest) with gsap from the CDN.
- [Magnitude local inference engine (magnitudedev)](tools/magnitude-local-inference-engine-magnitudedev.md): YOLO (your own risk): skips the installer route, auto-update off and localhost-only.
irm https://magnitude.dev/install.ps1 | iex (README.md:38), leave updates on, expose the server to other devices.
- [make-interfaces-feel-better (jakubkrehel)](tools/make-interfaces-feel-better-jakubkrehel.md): YOLO (your own risk): skips the pinned commit: npx skills add jakubkrehel/make-interfaces-feel-better.
- [make-sfx](tools/make-sfx.md): YOLO (your own risk): skips the version pin and the dedicated output folder.
npx -y make-sfx-mcp (README), newest npm version on every start.
- [Manim Community (animation engine)](tools/manim-community-animation-engine.md): YOLO (your own risk): skips the version pin, the update-check opt-out and reading scenes first.
pip install manim
- [manim-skill](tools/manim-skill.md): YOLO (your own risk): skips the commit pin and venv.
git clone https://github.com/Yusuke710/manim-skill and install the README packages globally (README:15-22).
- [manimate (bassimeledath)](tools/manimate-bassimeledath.md): YOLO (your own risk): skips the pins: npx @bassimeledath/manimate (its postinstall links the skill into every agent folder) and pip install manim.
- [ManiSkill](tools/maniskill.md): YOLO (your own risk): skips the separate venv, version pin and asset folder: pip install --upgrade mani_skill torch (README.md:34-36) into your main Python, assets in ~/.maniskill.
- [map-story-animation (treyscalez, Claude Maxxing)](tools/map-story-animation-treyscalez-claude-maxxing.md): YOLO (your own risk): skips the pinned copy, bundled fonts and pinned packages.
Download map-story-animation.zip from trey-masterclass.netlify.app and upload it in claude.ai Customize > Skills.
- [maquina-cortes-gta (pedroxcardoso)](tools/maquina-cortes-gta-pedroxcardoso.md): YOLO (your own risk): skips the fixes: bash install.sh (or install.ps1), which replaces both skill folders and runs setup with npm install.
- [marketingskills (coreyhaines31)](tools/marketingskills-coreyhaines31.md): YOLO (your own risk): skips picking folders at the reviewed commit.
/plugin marketplace add coreyhaines31/marketingskills, then install marketing-skills (all 53 skills, README.md:158-166), or npx skills add coreyhaines31/marketingskills -a claude-code (README.md:155).
- [MarkItDown MCP (Microsoft)](tools/markitdown-mcp-microsoft.md): YOLO (your own risk): skips Docker, the read-only mount and the pin.
pip install markitdown-mcp && claude mcp add markitdown -- markitdown-mcp
- [Mastra](tools/mastra.md): YOLO (your own risk): skips the version pins (gets 1.39.0 / core 1.83.0 from 2026-11-12, unreviewed); telemetry stays off only if you still set MASTRA_TELEMETRY_DISABLED=1.
npm create mastra@latest
- [MCP for Unity (CoplayDev)](tools/mcp-for-unity-coplaydev.md): YOLO (your own risk): skips the pin, telemetry off and the tool-group limit.
Install from #main with every group on.
- [MCP reference servers (filesystem, fetch, git, memory, sequential thinking, time, everything)](tools/mcp-reference-servers-filesystem-fetch-git-memory-sequential.md): YOLO (your own risk): skips the version pins (gets v2.4.0 from 2026-11-11, unreviewed), the folder and --repository limits.
claude mcp add memory -- cmd /c npx -y @modelcontextprotocol/server-memory (and the same unpinned for the others)
- [mcp-builder (Anthropic)](tools/mcp-builder-anthropic.md): YOLO (your own risk): skips copying only the one folder at the reviewed commit.
/plugin marketplace add anthropics/skills, then /plugin install example-skills@anthropic-agent-skills (installs all 12 example skills at HEAD, .claude-plugin/marketplace.json).
- [mcp-for-blender](tools/mcp-for-blender.md): YOLO (your own risk): skips safe mode, telemetry off and the pin.
Run the README installer and let the add-on update.
- [mcp-use](tools/mcp-use.md): YOLO (your own risk): skips the version pins and the telemetry switch.
Windows: pip install mcp-use and npx create-mcp-use-app@latest; telemetry stays on.
- [mcptoon](tools/mcptoon.md): YOLO (your own risk): skips the version pin and the no-takeover rule.
Windows: pip install mcptoon && mcptoon quickstart (rewrites all detected agents' MCP configs; mcptoon restore puts them back).
- [Meetily](tools/meetily.md): YOLO (your own risk): skips the v0.4.1 pin.
Install meetily_0.5.0_x64-setup.exe from the latest release.
- [MelonLoader (LavaGang)](tools/melonloader-lavagang.md): YOLO (your own risk): skips the version pin, the self-installed .NET 6 and the mod-source rule.
Windows: latest MelonLoader.Installer .exe, pick the game folder, add any mods; the loader downloads and silently runs the .NET 6 installer itself if needed.
- [Mem0](tools/mem0.md): YOLO (your own risk): skips OSS mode and telemetry off.
Install the cloud plugin with a Platform key and leave telemetry on.
- [MeshLine (pmndrs)](tools/meshline-pmndrs.md): YOLO (your own risk): skips the version pin.
npm install meshline
- [MicroDuck skill-tree dataset](tools/microduck-skill-tree-dataset.md): YOLO (your own risk): skips nothing extra worth skipping; the .sh rule stays.
Same download; skip pinning the revision.
- [microduck_rl (Pollen Robotics)](tools/microduck-rl-pollen-robotics.md): YOLO (your own risk): skips the pinned commit, --locked, offline wandb and the no-cloud rules. git clone https://github.com/pollen-robotics/microduck_rl && cd microduck_rl && uv sync, then uv run train Mjlab-Velocity-Flat-MicroDuck --env.scene.num-envs 4096 (add --hf-jobs to train on Hugging Face Jobs with your HF token and wandb key; uv run publish to upload policies to the Hub).
- [Microsoft Planetary Computer (STAC API + tiler)](tools/microsoft-planetary-computer-stac-api-tiler.md): YOLO (your own risk): skips the venv and the version pins.
pip install pystac-client planetary-computer
- [Mistral Vibe (CLI coding agent)](tools/mistral-vibe-cli-coding-agent.md): YOLO (your own risk): skips telemetry off, update checks off and the version pin.
uv tool install mistral-vibe && vibe
- [mitmproxy](tools/mitmproxy.md): YOLO (your own risk): skips removing the CA cert after testing (it keeps the ability to read HTTPS traffic routed through the proxy).
Run the Windows installer and trust the cert system-wide.
- [MLflow](tools/mlflow.md): YOLO (your own risk): skips the version pin and the telemetry switch.
Windows: pip install mlflow; usage telemetry stays on.
- [Molecular_Animation (AmadeusBio-ai)](tools/molecular-animation-amadeusbio-ai.md): YOLO (your own risk): skips the fixes: pip install -r requirements.txt, plus the Blender MCP add-on and server from docs/setup.md with Allow Online Access on.
- [MoneyPrinterTurbo (harry0703)](tools/moneyprinterturbo-harry0703.md): YOLO (your own risk): skips the 127.0.0.1 bind and the API key.
Windows: one-click package or webui.bat with default config; the API listens on 0.0.0.0:8080 with no auth, so anyone on your network can use it and spend your API credits.
- [Monid (Free Social API free tier)](tools/monid-free-social-api-free-tier.md): YOLO (your own risk): skips the connector-only route and the free-only check.
Paste into the agent: set up https://monid.ai/SKILL.md (installs @monid-ai/cli@latest globally and lets the agent pick paid endpoints).
- [Motion (React/JS animation library)](tools/motion-react-js-animation-library.md): YOLO (your own risk): skips the exact version pin.
npm install motion (README.md:16; latest version).
- [motion-director (sharbelxyz)](tools/motion-director-sharbelxyz.md): YOLO (your own risk): skips the pinned commit, the one-agent copy and the WSL fix. Inside WSL or Linux: curl -fsSL https://raw.githubusercontent.com/sharbelxyz/motion-director/main/install.sh | bash (README.md:26; installs the moving main branch into every agent folder it finds), then say "set up motion director" to your agent.
- [motion-explainer (Marwanenoudouar10)](tools/motion-explainer-marwanenoudouar10.md): YOLO (your own risk): skips the pinned commit and the saved lockfile. In WSL2: git clone https://github.com/Marwanenoudouar10/motion-explainer ~/.claude/skills/motion-explainer, then ask Claude Code for an explainer video and let it run npm install in each new project.
- [motion-graphics (Barty-Bart)](tools/motion-graphics-barty-bart.md): YOLO (your own risk): skips the pinned commit, the venv, the version pins and the Mixkit rule. README: npx skills add Barty-Bart/motion-graphics, then run motion-broll/scripts/setup.sh (pip --user or --break-system-packages numpy, latest playwright) and the skills' own pip and npm lines.
- [motion-palette-15 (liuhaisi2026212-maker)](tools/motion-palette-15-liuhaisi2026212-maker.md): YOLO (your own risk): skips the fixes: npx -y skills add liuhaisi2026212-maker/motion-palette-15 -g --all, plus remotion.mjs setup.
- [motion-promo-reels (david-d2c2)](tools/motion-promo-reels-david-d2c2.md): YOLO (your own risk): skips the fixes: curl -fsSL https://raw.githubusercontent.com/david-d2c2/motion-promo-reels/main/install.sh | bash, then npm install and any voice provider.
- [motion-reel (10291124jcjc-dotcom)](tools/motion-reel-10291124jcjc-dotcom.md): YOLO (your own risk): skips the date bound and the project folder: git clone into ~/.claude/skills and pip install playwright numpy scipy pillow.
- [motion-ui-videos (dauletbekalim)](tools/motion-ui-videos-dauletbekalim.md): YOLO (your own risk): skips the fixes: /plugin marketplace add dauletbekalim/motion-ui-videos, then /plugin install motion-ui-videos@motion-ui-videos and npm install.
- [motionboard](tools/motionboard.md): YOLO (your own risk): skips the commit pin and the no-keys render folder.
/plugin marketplace add krisyangdev/motionboard then /plugin install motionboard@motionboard, or npx skills add krisyangdev/motionboard (README), at HEAD.
- [motionbrief (YahyaLendani/motionbrief-claude-skills)](tools/motionbrief-yahyalendani-motionbrief-claude-skills.md): YOLO (your own risk): skips the commit pin.
npx skills add YahyaLendani/motionbrief-claude-skills (README Quick start; third-party installer, not reviewed), at HEAD.
- [motlab (staryone)](tools/motlab-staryone.md): YOLO (your own risk): skips the commit pin, the dry run and the no-update rule. npm install -g @motlab/cli then npx @motlab/cli setup (README); this always installs globally and copies the skills to %USERPROFILE%\.claude\\skills; update with npm install -g @motlab/cli@latest and motlab setup --update.
- [MoviePy](tools/moviepy.md): YOLO (your own risk): skips the commit pin (gets PyPI 2.2.1, older than the review) and the venv.
pip install moviepy
- [mrpaidsocial-video-editor-agent (mrpaidsocial)](tools/mrpaidsocial-video-editor-agent-mrpaidsocial.md): YOLO (your own risk): skips the fixes: bash scripts/setup.sh --demo --install-system, all API keys set, and here.now review links.
- [MuJoCo (Google DeepMind)](tools/mujoco-google-deepmind.md): YOLO (your own risk): skips the venv and the version pin.
pip install mujoco (README.md:93)
- [muse-tan X reader (nyanshiba)](tools/muse-tan-x-reader-nyanshiba.md): YOLO (your own risk): skips the single-file copy, the proxy rule and the no-polling rule.
Clone the whole repo at HEAD and use every skill, with --direct-network.
- [n8n Nod (personal agent)](tools/n8n-nod-personal-agent.md): YOLO (your own risk): skips analytics off, the self-hosted pin and the Open at login change.
Download nod-Setup-x64.exe from https://github.com/n8n-io/nod/releases/latest and run it.
- [n8n-skills (czlonkowski/n8n-skills)](tools/n8n-skills-czlonkowski-n8n-skills.md): YOLO (your own risk): skips the pin and self-hosting.
Install from main and use the hosted n8n-mcp.
- [Neat Icons (SVG library and paid MCP)](tools/neat-icons-svg-library-and-paid-mcp.md): YOLO (your own risk): skips the free-files-only rule and connects the paid hosted MCP.
claude mcp add --transport http neat-icons https://mcp.neaticons.com/mcp --header "Authorization: Bearer YOUR_SEAT_KEY"
- [nihongo](tools/nihongo.md): YOLO (your own risk): skips the release pin, the SHA-256 / attestation check, the ban on `npx skills update`, and leaving the PostToolUse hook off.
`npx skills add AnIT012/nihongo -g -a claude-code` then `echo '@~/.claude/skills/nihongo/ALWAYS.md' >> ~/.claude/CLAUDE.md` (README.md:31-32). Optional: copy `examples/hooks/claude-code-hook.json` into Claude Code hooks, and `pip install "git+https://github.com/AnIT012/nihongo.git@v3.0.0"`.
- [notebooklm-py (teng-lin)](tools/notebooklm-py-teng-lin.md): YOLO (your own risk): skips the spare account and the login limits.
Import cookies from your main browser account.
- [Notion MCP server (local, makenotion)](tools/notion-mcp-server-local-makenotion.md): YOLO (your own risk): skips the read-only integration and the pin.
claude mcp add notionApi -e NOTION_TOKEN=<token> -- npx -y @notionhq/notion-mcp-server
- [NumPy](tools/numpy.md): YOLO (your own risk): skips the venv and the version pin.
pip install numpy
- [Obsidian](tools/obsidian.md): YOLO (your own risk): skips Restricted mode.
Turn Restricted mode off and install community plugins without a review.
- [obsidian-skills (kepano)](tools/obsidian-skills-kepano.md): YOLO (your own risk): skips the commit pin and declining the global npm installs.
/plugin marketplace add kepano/obsidian-skills, /plugin install obsidian@obsidian-skills, and approve npm install -g defuddle / knap when asked.
- [og-video-preview (hubeiqiao)](tools/og-video-preview-hubeiqiao.md): YOLO (your own risk): skips the fixes: npx skills add hubeiqiao/og-video-preview (latest main) or /plugin marketplace add hubeiqiao/og-video-preview, and route B with Google Fonts.
- [oh-my-claudecode (OMC)](tools/oh-my-claudecode-omc.md): YOLO (your own risk): skips the pin, the local setup and the CLI pin. /plugin marketplace add https://github.com/Yeachan-Heo/oh-my-claudecode , /plugin install oh-my-claudecode , /omc-setup (default global overwrites ~/.claude/CLAUDE.md), npm i -g oh-my-claude-sisyphus@latest (README.md:61-90).
- [oh-my-hermes](tools/oh-my-hermes.md): YOLO (your own risk): skips the pin, script read and test profile.
curl -fsSL https://omher.app/install | sh with the auto update mode.
- [oil-ui (oil-oil)](tools/oil-ui-oil-oil.md): YOLO (your own risk): skips the commit pin and OIL_NO_UPDATE_CHECK=1.
Claude Code on Windows: add the skill; it checks ui.oiloil.org for updates each time it loads.
- [Ollama](tools/ollama.md): YOLO (your own risk): skips reading the Linux script first.
Linux: curl -fsSL https://ollama.com/install.sh | sh (official docs). Windows is the same as Safe install.
- [one-minute-remotion (itwanger)](tools/one-minute-remotion-itwanger.md): YOLO (your own risk): skips the pinned commit, the lockfile install, the Chrome path and the firewall limit. npx skills add itwanger/one-minute-remotion -g -a claude-code -y (README:59), then npm install in each project; the first render downloads Chromium.
- [Onyx](tools/onyx.md): YOLO (your own risk): skips the version pin, the localhost-only ports and installing Docker yourself.
Windows: irm https://raw.githubusercontent.com/onyx-dot-app/onyx/main/deployment/docker_compose/install.ps1 | iex (install.sh line 137). Linux/macOS: curl -fsSL https://onyx.app/install_onyx.sh | bash (README), image tag latest, ports open on all interfaces.
- [Open Higgsfield](tools/open-higgsfield.md): YOLO (your own risk): skips the commit pin, the localhost binding and the separate Blob store.
Windows: pnpm install && pnpm dev, or the hosted openhiggsfield.ai with your key.
- [Open Notebook](tools/open-notebook.md): YOLO (your own risk): skips the localhost ports and the 1.15.0 pin.
Use the compose file as shipped (v1-latest image, ports open to your network), still with your own key and password in .env.
- [Open WebUI](tools/open-webui.md): YOLO (your own risk): skips the 0.12.5 pin, OFFLINE_MODE, the localhost bind and the no-plugins rule.
The README Docker command: docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:main.
- [open-papertrail (jabbarlee)](tools/open-papertrail-jabbarlee.md): YOLO (your own risk): skips the fixes: npm install, npm run setup:chrome and npm run voice:setup.
- [OpenAEO (wespreadjam)](tools/openaeo-wespreadjam.md): YOLO (your own risk): skips the commit check and the update hold.
claude plugin marketplace add wespreadjam/openaeo and claude plugin install openaeo@jam, updates on.
- [OpenAI Agents SDK](tools/openai-agents-sdk.md): YOLO (your own risk): skips the venv and the tracing opt-out (traces go to your OpenAI account).
pip install openai-agents
- [opencode](tools/opencode.md): YOLO (your own risk): skips the ask rules, image off and the pin.
curl -fsSL https://opencode.ai/v2/install | bash with default allow.
- [OpenCodeReview (Alibaba)](tools/opencodereview-alibaba.md): YOLO (your own risk): skips the hand checksum check and the delegate-only rule.
irm https://open-codereview.ai/install.ps1 | iex (install.ps1:2), then ocr review with your own provider key.
- [OpenDuet](tools/openduet.md): YOLO (your own risk): skips the VM or rootless engine and telemetry off, so the supervisor controls your host Docker.
Follow the README on your main machine.
- [OpenIDEA (l0ng-ai)](tools/openidea-l0ng-ai.md): YOLO (your own risk): skips the checksum and the re-review.
OpenIDEA_0.1.45_x64-setup.exe from the GitHub release.
- [OpenLIT](tools/openlit.md): YOLO (your own risk): skips the version pin, the telemetry switch and localhost binding.
Windows: curl | sh installer from README.md:150; PostHog telemetry stays on.
- [OpenMausBot](tools/openmausbot.md): YOLO (your own risk): skips analytics off and the Full-access ban.
Run it hosted with Full access on.
- [OpenMontage](tools/openmontage.md): YOLO (your own risk): skips the budget, so paid tools run uncapped.
Clone and run as the README says.
- [OpenProject](tools/openproject.md): YOLO (your own risk): skips the localhost-only port and the data folders.
docker run -it -p 8080:80 -e SECRET_KEY_BASE=<secret> -e OPENPROJECT_HOST__NAME=localhost:8080 -e OPENPROJECT_HTTPS=false openproject/openproject:17 (quick start in the guide; reachable from your network, data lost when the container is removed).
- [openpyxl](tools/openpyxl.md): YOLO (your own risk): skips defusedxml and the version pin.
python -m pip install openpyxl
- [OpenSandbox](tools/opensandbox.md): YOLO (your own risk): skips the version pins, the 127.0.0.1 binding, the deny network policy and the metrics opt-out.
uvx opensandbox-server init-config ~/.sandbox.toml --example docker uvx opensandbox-server uv pip install opensandbox
- [OpenSEO](tools/openseo.md): YOLO (your own risk): skips turning off the self-host telemetry heartbeat.
Same plugin install; self-host without OPENSEO_TELEMETRY_DISABLED.
- [Openverse API](tools/openverse-api.md): YOLO (your own risk): skips the CC0-only filter.
Call https://api.openverse.org/v1/audio/?q=<search> and credit or drop each clip by its own licence (CC-BY needs credit; NC clips cannot go in monetized videos).
- [OpenVLA](tools/openvla.md): YOLO (your own risk): skips the revision pin and loopback bind.
Load openvla/openvla-7b from main and serve on 0.0.0.0.
- [Orca (Stably AI)](tools/orca-stably-ai.md): YOLO (your own risk): skips telemetry opt-out, the permission changes and the hook review; runs with the full-access defaults.
https://github.com/stablyai/orca/releases/latest/download/orca-windows-setup.exe
- [Oxylabs Web API MCP](tools/oxylabs-web-api-mcp.md): YOLO (your own risk): skips the commit pin.
claude mcp add --transport http --scope user oxylabs-web-api https://mcp.oxylabs.io/web-api-mcp --header "Authorization: Bearer $\{OXYLABS_WEB_API_KEY\}"
- [Pake](tools/pake.md): YOLO (your own risk): skips the version pin, the own-icon flag and the ask-first rule.
Windows: npm install -g pake-cli; answer yes to 'Rust not detected. Install now?' (winget install Rustlang.Rustup).
- [papertalk (AmirMakir)](tools/papertalk-amirmakir.md): YOLO (your own risk): skips the fixes: /plugin install papertalk --marketplace AmirMakir/papertalk with auto-update on, and an ElevenLabs key.
- [parallax-doc (sanskarprajapati)](tools/parallax-doc-sanskarprajapati.md): YOLO (your own risk): skips the fixes: /plugin marketplace add sanskarprajapati/parallax-doc, then the scripts as shipped (npx --yes hyperframes, latest).
- [Parselmouth](tools/parselmouth.md): YOLO (your own risk): skips the hash pin and the script rule. pip install praat-parselmouth (README).
- [PdfCraft](tools/pdfcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/pdfcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [PeakCut](tools/peakcut.md): YOLO (your own risk): skips the commit pin, the update-check switch and the localhost-only rule.
git clone https://github.com/haziqahmedqasmi/PeakCut, pip install -r requirements.txt, python -m studio.server (follows main, update banner on).
- [Phone Harness](tools/phone-harness.md): YOLO (your own risk): skips the spare phone and both switches.
Install with --upgrade on your main phone as install.md says.
- [Phone Senses (LSUDOKO)](tools/phone-senses-lsudoko.md): YOLO (your own risk): skips the commit pin, loopback binding and OTP reveal off.
hermes plugins install phone-senses, and run the helper with --host 0.0.0.0.
- [PhotoCraft](tools/photocraft.md): YOLO (your own risk): skips copies, backups and manual updates.
Install from getartcraft.com, open your real files and accept in-app updates.
- [Pinokio](tools/pinokio.md): YOLO (your own risk): skips the VM.
Install on your main PC and run any community script.
- [Piper (OHF-Voice)](tools/piper-ohf-voice.md): YOLO (your own risk): skips the venv, version pin and 127.0.0.1 binding.
pip install piper-tts && python -m piper.http_server -m en_US-lessac-medium
- [pixelfx](tools/pixelfx.md): YOLO (your own risk): skips the commit pin and the localhost-only gallery.
/plugin marketplace add patch-gg/pixelfx, then /plugin install pixelfx@pixelfx (README), and node tools/serve.mjs for the gallery (reachable from your whole network).
- [Pixelorama (Orama-Interactive)](tools/pixelorama-orama-interactive.md): YOLO (your own risk): skips the extension restriction.
winget install pixelorama
- [Plane](tools/plane.md): YOLO (your own risk): skips the localhost binding and telemetry switch-off.
Follow the official Docker Compose guide as written (telemetry stays on).
- [planning-with-files (OthmanAdi)](tools/planning-with-files-othmanadi.md): YOLO (your own risk): skips the pin and the diff check.
Install from main and let any tool write the plan files.
- [Playwright + Chromium](tools/playwright-chromium.md): YOLO (your own risk): skips the venv and version pin, and downloads every browser.
pip install playwright
playwright install
- [Playwright CLI](tools/playwright-cli.md): YOLO (your own risk): skips the version pin and the in-memory profile.
npm install -g @playwright/cli@latest, playwright-cli install --skills (README), and open --persistent or --profile pointed at your own browser profile.
- [Playwright MCP](tools/playwright-mcp.md): YOLO (your own risk): skips the version pin.
claude mcp add playwright npx @playwright/mcp@latest (package README on npm).
- [Pool CLI (ram-company)](tools/pool-cli-ram-company.md): YOLO (your own risk): skips telemetry off and the Homebrew route.
The site's curl | bash installer (pool.day/cli), telemetry left on.
- [portal-coder-premium / portal-coder-mid profiles](tools/portal-coder-premium-portal-coder-mid-profiles.md): YOLO (your own risk): skips removing the smart_policy auto-approvals.
hermes profile install github.com/notwitcheer/portal-coder-premium --alias and keep its config.yaml as shipped (package installs and feature-branch pushes run without asking).
- [Postiz agent (MCP + CLI + skill)](tools/postiz-agent-mcp-cli-skill.md): YOLO (your own risk): skips the pin, key auth and post approval.
npm install -g postiz, postiz auth:login, let the agent post.
- [postiz-content-skills (Postiz)](tools/postiz-content-skills-postiz.md): YOLO (your own risk): skips the pinned commit, the --skills-only limit and the version pins. README: ./install.sh (installs ffmpeg/jq with sudo, four global npm CLIs, Chromium, six third-party skills and the claude-seo plugin, all latest), then /content-setup to enter keys.
- [pressure-field-experiment (Govcraft)](tools/pressure-field-experiment-govcraft.md): YOLO (your own risk): skips the commit pin, the container and the kept lock file.
git clone https://github.com/Govcraft/pressure-field-experiment; cargo build; cargo run -p schedule-experiment
- [print3d](tools/print3d.md): YOLO (your own risk): skips the container.
Add the print3d MCP to Hermes on your PC's local backend.
- [prompt-cache-control mod (aitmpl)](tools/prompt-cache-control-mod-aitmpl.md): YOLO (your own risk): skips validate and the commit pin.
npx claude-code-templates@latest --mod observability/prompt-cache-control
- [promptfoo](tools/promptfoo.md): YOLO (your own risk): skips the telemetry and update opt-outs and the pin.
npm install -g promptfoo (README; global, latest), default telemetry and remote generation on.
- [Puppeteer](tools/puppeteer.md): YOLO (your own risk): skips the exact pin and lockfile.
npm i puppeteer (pptr.dev).
- [PyBullet (Bullet Physics)](tools/pybullet-bullet-physics.md): YOLO (your own risk): skips the venv and the version pin.
pip install pybullet (README.md:14, 37)
- [pykakasi](tools/pykakasi.md): YOLO (your own risk): skips the virtual environment and the exact pin.
`pip install pykakasi`
- [pyloudnorm](tools/pyloudnorm.md): YOLO (your own risk): skips the virtual environment and the exact pin.
`pip install pyloudnorm`
- [PySceneDetect](tools/pyscenedetect.md): YOLO (your own risk): skips the virtual environment and the exact pin.
`pip install --upgrade scenedetect`
- [pysubs2](tools/pysubs2.md): YOLO (your own risk): skips the venv, the version pin and the -o output folder.
pip install pysubs2
- [QMD (Tobi Lutke local docs search)](tools/qmd-tobi-lutke-local-docs-search.md): YOLO (your own risk): skips the version pin and the localhost and local-model rules.
npx @tobilu/qmd mcp
- [r2ai](tools/r2ai.md): YOLO (your own risk): skips the local model and yolo off.
Use a cloud key on Windows and set r2ai.auto.yolo=true.
- [RAD Debugger (Epic Games)](tools/rad-debugger-epic-games.md): YOLO (your own risk): skips the source build and runs the newest alpha raddbg.exe straight from the release page.
Download raddbg.exe from the latest release and run it.
- [radare2](tools/radare2.md): YOLO (your own risk): skips the 6.2.4 pin and the no-r2pm rule.
Download the latest radare2-<version>-w64.zip (6.2.6 on 2026-11-16) and install r2pm plugins as you like.
- [RapidOCR](tools/rapidocr.md): YOLO (your own risk): skips the virtual environment and the exact pin.
`pip install rapidocr onnxruntime`
- [rdr2-companion (Bagomojo)](tools/rdr2-companion-bagomojo.md): YOLO (your own risk): skips the commit pin and the no-vault-script rule.
Windows: latest clone, setup.cmd, and the optional vault script (runs PowerShell with -ExecutionPolicy Bypass).
- [REA (Reverse Engineer Anything) MCP + skill](tools/rea-reverse-engineer-anything-mcp-skill.md): YOLO (your own risk): skips the version pin and the per-change config review.
Claude Code: npx rea-agents setup with the defaults.
- [rea-video (video breakdown skill)](tools/rea-video-video-breakdown-skill.md): YOLO (your own risk): skips the commit pin and the no-VLM rule.
git clone https://github.com/JuneYaooo/rea-video && bash rea-video/scripts/install_skill.sh
- [React Three Fiber (R3F)](tools/react-three-fiber-r3f.md): YOLO (your own risk): skips the exact reviewed pins.
`npm install three @react-three/fiber`
- [Real SFX (Clipwing skills/real-sfx)](tools/real-sfx-clipwing-skills-real-sfx.md): YOLO (your own risk): skips the commit pin and the optional-step limits.
Clone main and copy skills\\real-sfx as in the Install notes; run any optional setup the skill asks for.
- [rembg](tools/rembg.md): YOLO (your own risk): skips the venv, the version pin and the 127.0.0.1 server bind.
pip install "rembg[cpu,cli]"
rembg s
- [Remotion (framework, v4)](tools/remotion-framework-v4.md): YOLO (your own risk): skips the exact pins.
`npx create-video@latest`
- [Remotion agent skills (official)](tools/remotion-agent-skills-official.md): YOLO (your own risk): skips the installer version pin and the telemetry switch.
npx skills add remotion-dev/skills
- [Remotion Motion Graphics Skills](tools/remotion-motion-graphics-skills.md): YOLO (your own risk): skips the commit pin and the manual copy.
Run the README one-liner curl ... install.sh | bash in Git Bash or WSL (bash script), which installs both skill sets at HEAD with npx -y.
- [remotion-claude-template (jpooksy)](tools/remotion-claude-template-jpooksy.md): YOLO (your own risk): skips the pinned commit, npm ci and the permission prompts. Windows: git clone the repo, open Claude Code in it and let it run npm install and npx remotion studio itself as CLAUDE.md:22 says.
- [remotion-qa (GroMarketing)](tools/remotion-qa-gromarketing.md): YOLO (your own risk): skips the commit pin, --ignore-scripts and your own ffmpeg. npm install --save-dev remotion-qa (README.md:52; ffmpeg-static downloads its ffmpeg binary) or plain npx remotion-qa (latest from npm each time); Claude Code plugin: /plugin install remotion-qa@remotion-qa (README.md:198).
- [remotion-shorts-skill (social-media-skills)](tools/remotion-shorts-skill-social-media-skills.md): YOLO (your own risk): skips the commit pin, the hand copy and leaving WoopSocial off. npx skills add social-media-skills/remotion-shorts-skill -g -a claude-code -y (README.md:62; third-party installer, global, no prompts, moving main branch), then let the agent run setup.mjs and connect WoopSocial with claude mcp add --transport http woopsocial https://api.woopsocial.com/mcp (woopsocial.md:30).
- [Replay Theater (Anthropic example mod)](tools/replay-theater-anthropic-example-mod.md): YOLO (your own risk): skips the commit pin.
Install from the repo HEAD as in mods/README.md.
- [ReVa (reverse-engineering-assistant)](tools/reva-reverse-engineering-assistant.md): YOLO (your own risk): skips Scripting off and the VM.
Install with every tool group on and open samples on your PC.
- [Reverse API Engineer (kalil0321)](tools/reverse-api-engineer-kalil0321.md): YOLO (your own risk): skips the version pin and manual mode.
uv tool install reverse-api-engineer && reverse-api-engineer
- [Rhubarb Lip Sync](tools/rhubarb-lip-sync.md): YOLO (your own risk): skips the version pin and the own-audio rule.
Download the latest release zip and run it on any audio.
- [rizin](tools/rizin.md): YOLO (your own risk): skips the per-user PATH and the VM for unknown samples.
Unzip the latest Windows release and run rizin.exe.
- [roadmap-skill (shiquda)](tools/roadmap-skill-shiquda.md): YOLO (your own risk): skips the version pin.
claude mcp add roadmap "npx -y roadmap-skill"
- [roblox-reels-skill (playlikemen)](tools/roblox-reels-skill-playlikemen.md): YOLO (your own risk): skips the pin, the audio swap, the key rule and the agent-folder rule.
curl -fsSL https://raw.githubusercontent.com/playlikemen/roblox-reels-skill/main/install.sh | bash, or /plugin marketplace add playlikemen/roblox-reels-skill then /plugin install roblox-reels@roblox-reels.
- [robosuite](tools/robosuite.md): YOLO (your own risk): skips the separate env and version pin: pip install robosuite (docs/installation.md:12) into your main Python.
- [ROS 2](tools/ros-2.md): YOLO (your own risk): skips the LTS choice and the official-docs-only rule.
Install the rolling distro from docs.ros.org.
- [Rune Icons (SVG library and local MCP)](tools/rune-icons-svg-library-and-local-mcp.md): YOLO (your own risk): skips the version pin and the local node path.
claude mcp add runeicons -- npx -y runeicons-mcp
- [rust-analyzer-mcp (zeenix)](tools/rust-analyzer-mcp-zeenix.md): YOLO (your own risk): skips the version pin, --locked and the per-project scope.
cargo install rust-analyzer-mcp, then add it user-wide in ~/.claude.json (README "Configuration", Option 2).
- [RustDesk](tools/rustdesk.md): YOLO (your own risk): skips 2FA and the Tailscale whitelist.
Default install with the public ID server and one-time passwords.
- [RVC WebUI (Retrieval-based Voice Conversion)](tools/rvc-webui-retrieval-based-voice-conversion.md): YOLO (your own risk): skips the firewall rule and the own-voices rule.
Load community voice models with the UI open on your LAN.
- [satellite.js](tools/satellite-js.md): YOLO (your own risk): skips the exact pin.
npm install satellite.js
- [Savvy Progress](tools/savvy-progress.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add johnnyvizz/claude-kit then /plugin install savvy-progress@claude-kit (README) at HEAD.
- [Scenario Agent Skills (scenario-labs)](tools/scenario-agent-skills-scenario-labs.md): YOLO (your own risk): skips the commit pin, the per-run price check and the no-unattended rule.
Claude Code on Windows: npx skills add scenario-labs/skills (README.md:50-75) plus the hosted Scenario MCP; unattended runs spend credits on the top-ranked model without asking.
- [Scrapling](tools/scrapling.md): YOLO (your own risk): skips the pin, the lockfile and the manual browser step. pip install "scrapling[all]" then scrapling install --force (agent-skill SKILL.md:43-48), which also runs playwright install-deps (system packages on Linux/WSL).
- [scroll-craft](tools/scroll-craft.md): YOLO (your own risk): skips the commit pin and the localhost-only preview.
/plugin marketplace add nateherkai/scroll-craft then /plugin install nateherk-design (README lines 125-129) at HEAD, and serve.mjs --lan.
- [secret-redactor mod (aitmpl)](tools/secret-redactor-mod-aitmpl.md): YOLO (your own risk): skips validate, the commit pin and the extra patterns.
npx claude-code-templates@latest --mod security/secret-redactor
- [seo-skills (Illyism)](tools/seo-skills-illyism.md): YOLO (your own risk): skips project scope and the no-hosted-MCP rule.
Install it as a plugin user-wide and connect the hosted MCPs from the README.
- [Serena (oraios, semantic code MCP)](tools/serena-oraios-semantic-code-mcp.md): YOLO (your own risk): skips the shell-tool exclusion, the dashboard setting and the commit pin.
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context claude-code --project "$(pwd)"
- [SFX Kit (wyzowl)](tools/sfx-kit-wyzowl.md): YOLO (your own risk): skips the pinned commit.
git clone https://github.com/wyzowl/sfx-kit and use the latest main.
- [sgp4 (python-sgp4)](tools/sgp4-python-sgp4.md): YOLO (your own risk): skips the venv and the version pin.
pip install sgp4
- [shadcn/ui (+ shadcn MCP server)](tools/shadcn-ui-shadcn-mcp-server.md): YOLO (your own risk): skips the version pin.
npx shadcn@latest init, and npx shadcn@latest mcp for Claude Code
- [shazamio](tools/shazamio.md): YOLO (your own risk): skips the virtual environment and the exact pin.
`pip install shazamio`
- [Sherlock (username OSINT CLI)](tools/sherlock-username-osint-cli.md): YOLO (your own risk): skips the proxy, manifest and consent rules.
pipx install sherlock-project and look anyone up from your IP.
- [Shotkit (whystrohm)](tools/shotkit-whystrohm.md): YOLO (your own risk): skips the pinned commit, project scope and pinned validators. In Claude Code: /plugin install shotkit --marketplace whystrohm/shotkit (older: /plugin marketplace add whystrohm/shotkit then /plugin install shotkit@shotkit), or clone and ./install.sh (installs to ~/.claude). Put your FAL_KEY in .env and generate with --yes.
- [skill-distill (teach cheaper models a skill)](tools/skill-distill-teach-cheaper-models-a-skill.md): YOLO (your own risk): skips the commit pin and the throwaway VM.
git clone https://github.com/sybil-solutions/skill-distill && ln -s "$PWD/skill-distill/skills/skill-distill" ~/.claude/skills/skill-distill
- [SkillEvaluator (NVIDIA)](tools/skillevaluator-nvidia.md): YOLO (your own risk): skips the version pin, --no-llm and the key unsetting.
`uv tool install skillevaluator` then `skillevaluator tier1 ./skill` (sends skill text to whichever model key is set).
- [Social Media Skills (charlie947)](tools/social-media-skills-charlie947.md): YOLO (your own risk): skips the commit pin and the folder copy.
/plugin marketplace add charlie947/social-media-skills then /plugin install social-media-skills (README lines 113-122) at HEAD.
- [SoundCraft](tools/soundcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/soundcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [SoundKit (Soundza)](tools/soundkit-soundza.md): YOLO (your own risk): skips the pinned files and the no-account rule. README: npx shadcn add @soundza/remotion @soundza/<name>, npx skills add soundza/soundkit, and let the skill run 'soundza signin' (key saved in .env) to search, download and generate Soundza-licensed sounds.
- [Stable Audio Tools (Stability AI)](tools/stable-audio-tools-stability-ai.md): YOLO (your own risk): skips the commit pin, the Python 3.10 venv and the inference-only extras.
pip install "stable-audio-tools[train]" (README.md:37)
- [Stable Video Diffusion / generative-models (Stability AI)](tools/stable-video-diffusion-generative-models-stability-ai.md): YOLO (your own risk): skips the official-weights-and-configs-only rule.
Windows: clone, install and load any checkpoint or config you find; a malicious one runs code on your PC.
- [Stageshow skill (benjitaylor/skills)](tools/stageshow-skill-benjitaylor-skills.md): YOLO (your own risk): skips the commit pin and the per-command approval.
npx skills add benjitaylor/skills --skill stageshow (README; unpinned third-party installer), at HEAD, with commands auto-approved.
- [STE80 Humanizer (Dodaios)](tools/ste80-humanizer-dodaios.md): YOLO (your own risk): skips the commit pin.
claude plugin marketplace add Dodaios/ste80-humanizer && claude plugin install ste80-humanizer@ste80-humanizer
- [stickman-video-director (kaomei)](tools/stickman-video-director-kaomei.md): YOLO (your own risk): skips the commit pin, the hand copy and the credit cap. npx skills add kaomei/stickman-video-director --skill directing-stickman-videos (installation-troubleshooting.md:10; third-party installer, moving main branch, asks which agent and scope), or paste the README's "Help me install this skill" prompt and let the agent set up what is missing.
- [Stitch skills](tools/stitch-skills.md): YOLO (your own risk): skips copying single folders, the SKILL.md key edit and the own-site rule.
Claude Code (Windows): run the README's npx plugins add command and let upload-to-stitch pull the key from ~/.claude.json.
- [story-animator](tools/story-animator.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add deenukhan/story-animator then /plugin install story-animator@story-animator (README) at HEAD.
- [Strata runtime (Niko1221/Strata)](tools/strata-runtime-niko1221-strata.md): YOLO (your own risk): skips the read-before-run, the Python pre-install and the agent ask-first step.
Windows (PowerShell): the README's irm | iex install from the latest release; START-HERE.bat installs Python silently if missing. Still never set STRATA_SKIP_SHA256=1.
- [SudachiPy + jaconv](tools/sudachipy-jaconv.md): YOLO (your own risk): skips the wheel-only hash pin. pip install sudachipy sudachidict_core jaconv (PyPI; the dictionary package is about 77 MB).
- [Superpowers](tools/superpowers.md): YOLO (your own risk): skips the telemetry opt-out (the brainstorm page fetches its logo from primeradiant.com).
/plugin install superpowers@claude-plugins-official
- [SVG.js](tools/svg-js.md): YOLO (your own risk): skips the version pin and local bundling.
<script src="https://cdn.jsdelivr.net/npm/@svgdotjs/svg.js"></script>
- [T3 Code](tools/t3-code.md): YOLO (your own risk): skips approval mode and telemetry off.
Install with the one-line installer and keep full access.
- [taste-skill](tools/taste-skill.md): YOLO (your own risk): skips the commit pin, the ban on install.sh, and deleting the Stop hook, so gate.mjs can run on every Claude Code stop.
Run the repo's `install.sh` from HEAD, leaving the hooks block in SKILL.md.
- [tauri](tools/tauri.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri = "2"
- [tauri-cli](tools/tauri-cli.md): YOLO (your own risk): skips the version pin and --locked.
cargo install tauri-cli
- [tauri-plugin-autostart](tools/tauri-plugin-autostart.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-autostart = "2"
- [tauri-plugin-deep-link](tools/tauri-plugin-deep-link.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-deep-link = "2"
- [tauri-plugin-log](tools/tauri-plugin-log.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-log = "2"
- [tauri-plugin-single-instance](tools/tauri-plugin-single-instance.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-single-instance = "2"
- [tauri-plugin-store](tools/tauri-plugin-store.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-store = "2"
- [tauri-plugin-updater](tools/tauri-plugin-updater.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-updater = "2"
- [tauri-plugin-window-state](tools/tauri-plugin-window-state.md): YOLO (your own risk): skips the exact pin.
Cargo.toml: tauri-plugin-window-state = "2"
- [teardown skill](tools/teardown-skill.md): YOLO (your own risk): skips the commit pin and the lockfile install, and installs globally.
npx skills add elvarofficial/teardown -g -a claude-code, then npm install && npx playwright install chromium in the folder (package.json setup script).
- [Terminal Browser](tools/terminal-browser.md): YOLO (your own risk): skips telemetry off and the script read.
curl -fsSL https://terminal-browser.sh/install | bash.
- [Terrain3D (TokisanGames)](tools/terrain3d-tokisangames.md): YOLO (your own risk): skips the project backup.
Install Terrain3D from the Godot Asset Library into your main project.
- [theme-factory (Anthropic)](tools/theme-factory-anthropic.md): YOLO (your own risk): skips copying only the one folder at the reviewed commit.
/plugin marketplace add anthropics/skills, then /plugin install example-skills@anthropic-agent-skills (installs all 12 example skills at HEAD).
- [thinking-orbs (Jakub Antalik)](tools/thinking-orbs-jakub-antalik.md): YOLO (your own risk): skips the 0.3.1 pin and --ignore-scripts: npm install thinking-orbs (gets latest 0.3.2, built from a commit on no branch of the repo).
- [ThinkingOrbs (haplollc)](tools/thinkingorbs-haplollc.md): YOLO (your own risk): skips the exact 1.1.0 pin: README default .package(url: "https://github.com/haplollc/ThinkingOrbs", from: "1.0.0"), which floats to any later 1.x.
- [three-bvh-csg (with three-mesh-bvh)](tools/three-bvh-csg-with-three-mesh-bvh.md): YOLO (your own risk): skips the exact pins on the reviewed versions.
`npm install three-bvh-csg three-mesh-bvh`
- [three.js (three@0.186.1)](tools/three-js-three-0-186-1.md): YOLO (your own risk): skips the exact reviewed pin.
`npm install three`
- [Threejs-Awesome-Graphics-Agent-Skills (scottstts)](tools/threejs-awesome-graphics-agent-skills-scottstts.md): YOLO (your own risk): skips the pinned commit and the hand-picked folders.
`npx threejs-awesome-graphics-agent-skills install`
- [tiktok-video-skills](tools/tiktok-video-skills.md): YOLO (your own risk): skips the commit pin and the pinned Playwright.
/plugin marketplace add iart-ai/tiktok-video-skills
/plugin install tiktok-video-skills (README), and use scripts/seek-shot.sh as shipped.
- [TinyFish (MCP + Claude Code plugin + connector)](tools/tinyfish-mcp-claude-code-plugin-connector.md): YOLO (your own risk): skips the wallet deny and the doctor block.
Install the plugin as its README says and allow every tool.
- [TokenEconomizer (Microsoft)](tools/tokeneconomizer-microsoft.md): YOLO (your own risk): skips the commit pin and toolprune=propose (auto pruning writes deny rules to .claude/settings.local.json).
`git clone https://github.com/microsoft/TokenEconomizer.git && claude plugin marketplace add "$PWD/TokenEconomizer" && claude plugin install tokeneconomizer@tokeneconomizer`
- [TradingAgents (TauricResearch/TradingAgents)](tools/tradingagents-tauricresearch-tradingagents.md): YOLO (your own risk): skips the update-check opt-out and the capped keys.
git clone the repo, pip install ., add keys to .env and run it.
- [Trail of Bits skills (trailofbits/skills)](tools/trail-of-bits-skills-trailofbits-skills.md): YOLO (your own risk): skips choosing plugins (installs modern-python shims and gh-cli hooks too).
/plugin marketplace add trailofbits/skills, then install every plugin.
- [Transformers.js (@huggingface/transformers)](tools/transformers-js-huggingface-transformers.md): YOLO (your own risk): skips the exact pin and the pinned model revisions.
`npm install @huggingface/transformers`
- [Troika (three-text)](tools/troika-three-text.md): YOLO (your own risk): skips the version pin and self-hosted fonts (fonts load from Google Fonts and jsDelivr).
npm install troika-three-text three
- [TruLens](tools/trulens.md): YOLO (your own risk): skips the version pin.
Windows: pip install trulens; still leave the OpenCode connector off unless you set its command.
- [ts-fsrs](tools/ts-fsrs.md): YOLO (your own risk): skips the exact pin and allows the unreviewed native optimizer.
npm install ts-fsrs @open-spaced-repetition/binding
- [tstack (t3dotgg)](tools/tstack-t3dotgg.md): YOLO (your own risk): skips the commit pin and the deny rules that block `gh pr merge` and the GitHub MCP merge tool, so full-send can merge PRs and force-push.
Copy the skills as the README says, without those deny rules.
- [typos-cli](tools/typos-cli.md): YOLO (your own risk): skips forcing crash reports to stderr instead of %TEMP%, ignoring parent-folder typos configs, and skipping the global gitignore lookup in .gitconfig.
cargo install typos-cli --version 1.53.0 --locked
typos
- [UI SDK (vercel-labs/ui)](tools/ui-sdk-vercel-labs-ui.md): YOLO (your own risk): skips the pin, --ignore-scripts, and the pin-or-self-host rule for web.js.
`npm install @ui-sdk/react @ui-sdk/core` (or the adapter) and `npx skills add vercel-labs/ui --skill ui-sdk` (README).
- [ui-ux-pro-max skill](tools/ui-ux-pro-max-skill.md): YOLO (your own risk): skips leaving out the stack/ template (auto-enables its project MCP servers and allows reading your home folder).
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill, then copy stack/ into the project as stack/docs/SETUP.md describes.
- [UltraUI three-instanced-crowds skill](tools/ultraui-three-instanced-crowds-skill.md): YOLO (your own risk): skips the commit pin and the single-folder copy.
The README route npx skills add (CLAUDE.md line 15; third-party installer, not reviewed), at HEAD.
- [Understand Anything](tools/understand-anything.md): YOLO (your own risk): skips the commit pin, the tarball refusal and auto-update off.
/plugin marketplace add Egonex-AI/Understand-Anything, /plugin install understand-anything (README) at HEAD, accept the npx dashboard tarball and turn on --auto-update.
- [underthesea](tools/underthesea.md): YOLO (your own risk): skips the hash check, version pins and function limits: pip install underthesea (latest, any extras), and use download-model, deep models and the agent as documented.
- [Unslop (UI design skill)](tools/unslop-ui-design-skill.md): YOLO (your own risk): skips the commit pin, project-only scope and audit-first step.
git clone https://github.com/heydamir/unslop && mkdir -p ~/.claude/skills && cp -r unslop/skills/unslop ~/.claude/skills/
- [unslop-anything (AI-looking UI fixer)](tools/unslop-anything-ai-looking-ui-fixer.md): YOLO (your own risk): skips the commit pin and adds the edit hook.
npx unslop-anything && npx unslop-anything hook
- [Unsloth](tools/unsloth.md): YOLO (your own risk): skips the version pin, the script-installer ban and UNSLOTH_DISABLE_STATISTICS.
Windows: irm | iex installer from the README; the load-time stats download stays on.
- [Upload-Post MCP](tools/upload-post-mcp.md): YOLO (your own risk): skips the hosted-only rule (local npx mode can upload any absolute local file path, src/tools/upload.ts:625).
Install the official Upload-Post plugin from the Claude directory (README.md:23).
- [UX/UI Agent Skills (XIAS, plugin87)](tools/ux-ui-agent-skills-xias-plugin87.md): YOLO (your own risk): skips the commit pin (gets v3.1.0, unreviewed).
/plugin marketplace add plugin87/ux-ui-agent-skills then /plugin install ux-ui-agent-skills@ux-ui-agent-skills
- [Vane](tools/vane.md): YOLO (your own risk): skips the localhost bind.
docker run -d -p 3000:3000 -v vane-data:/home/vane/data --name vane itzcrazykns1337/vane:latest (README); anyone on your network can use it.
- [VectorCraft](tools/vectorcraft.md): YOLO (your own risk): skips copies, backups and manual updates.
Install from getartcraft.com, open your real files and accept in-app updates.
- [Venice Hermes plugin (veniceai)](tools/venice-hermes-plugin-veniceai.md): YOLO (your own risk): skips the pin and the private-model rule.
Install from the Hermes plugin catalog and use any Venice model.
- [Vercel](tools/vercel.md): YOLO (your own risk): skips the pinned project-local CLI and telemetry off.
`npm i -g vercel` (Vercel CLI docs).
- [Vercel agent-skills (vercel-labs/agent-skills)](tools/vercel-agent-skills-vercel-labs-agent-skills.md): YOLO (your own risk): skips the commit pin and the guidelines pin (rules follow main).
npx skills add vercel-labs/agent-skills
- [Vercel AI SDK](tools/vercel-ai-sdk.md): YOLO (your own risk): skips the version pin (gets 7.0.173 from 2026-11-13, unreviewed).
npm install ai
- [Vibe Kanban (BloopAI)](tools/vibe-kanban-bloopai.md): YOLO (your own risk): skips the permission-profile change; agents run with --dangerously-skip-permissions or their yolo modes.
npx vibe-kanban with defaults.
- [vibe-zhishi (gnipbao)](tools/vibe-zhishi-gnipbao.md): YOLO (your own risk): skips the pinned commit and pinned HyperFrames. In the workspace: git clone https://github.com/gnipbao/vibe-zhishi .claude/skills/vibe-zhishi, run npx hyperframes skills update, and let Claude Code follow the references as written (including hyperframes@latest upgrade).
- [vidbucks (eynalliomer)](tools/vidbucks-eynalliomer.md): YOLO (your own risk): skips the pinned commit, venv and renderer fixes: install it as a plugin from main and let its setup skill install everything, HyperFrames and flow-bridge included.
- [video-director (win4r)](tools/video-director-win4r.md): YOLO (your own risk): skips the commit pin and the venv.
git clone https://github.com/win4r/video-director && pip install numpy Pillow
- [Video2X](tools/video2x.md): YOLO (your own risk): skips the CLI-only route; the Qt6 GUI's source is not in the reviewed repo (no GUI folder or submodule at 7db9c18), so the GUI is unreviewed.
video2x-qt6-windows-amd64-installer.exe from the 6.4.0 release (README.md:56).
- [Vite](tools/vite.md): YOLO (your own risk): skips the exact reviewed pin.
`npm create vite@latest` (vite.dev Getting Started).
- [vite-plugin-pwa](tools/vite-plugin-pwa.md): YOLO (your own risk): skips the exact version pin, the lockfile install and the update prompt. npm i vite-plugin-pwa -D (README), then VitePWA(\{ registerType: 'autoUpdate' \}).
- [Voicebox (jamiepine)](tools/voicebox-jamiepine.md): YOLO (your own risk): skips localhost-only and the update hold.
Install the latest release, accept updates, and start the server with --host 0.0.0.0 for other devices.
- [VoiceStudio](tools/voicestudio.md): YOLO (your own risk): skips source builds and the Nano rule.
curl -fsSL https://voicestudio.sh/install | sh with every engine.
- [Wan2.1 (Wan-Video)](tools/wan2-1-wan-video.md): YOLO (your own risk): skips the commit pin, the venv and the local-only prompt rule.
git clone, pip install -r requirements.txt, --use_prompt_extend with dashscope and your DASH_API_KEY.
- [Wan2.2 (Wan-Video)](tools/wan2-2-wan-video.md): YOLO (your own risk): skips the commit pin, the torch 2.6 floor and the local-only prompt rule.
git clone, pip install -r requirements.txt, --use_prompt_extend with dashscope and your DASH_API_KEY.
- [Watch (claude-video)](tools/watch-claude-video.md): YOLO (your own risk): skips the commit pin, the local-only engine and the no-cookies rule.
/plugin marketplace add bradautomates/claude-video then /plugin install watch@claude-video (README) at HEAD, gemini engine, cookies and WhisperX as you like.
- [web-artifacts-builder (Anthropic)](tools/web-artifacts-builder-anthropic.md): YOLO (your own risk): skips installing pnpm yourself first, so the script runs `npm install -g pnpm` globally.
`/plugin marketplace add anthropics/skills` then `/plugin install example-skills@anthropic-agent-skills`
- [web-quality-skills](tools/web-quality-skills.md): YOLO (your own risk): skips the exact npx versions and uses the skill's global install.
/plugin marketplace add addyosmani/web-quality-skills
/plugin install web-quality-skills@addy-web-quality-skills
npm install -g @axe-core/cli
- [webapp-testing (Anthropic)](tools/webapp-testing-anthropic.md): YOLO (your own risk): skips copying only the one folder.
Install the whole example-skills plugin.
- [WebBrain browser agent (webbrain-one)](tools/webbrain-browser-agent-webbrain-one.md): YOLO (your own risk): skips the separate profile, captcha solvers off and the local model.
Install from the store in your main browser profile with any provider key.
- [WebGL Fluid Simulation](tools/webgl-fluid-simulation.md): YOLO (your own risk): skips the tracker blocker and the analytics removal.
Open the official demo or copy the repo files as they are.
- [what-if-animation](tools/what-if-animation.md): YOLO (your own risk): skips the commit pin.
Clone at HEAD as in the README.
- [Whisper (OpenAI)](tools/whisper-openai.md): YOLO (your own risk): skips the venv and the version pin.
pip install -U openai-whisper (PyPI) into your main Python, plus ffmpeg.
- [WhisperX](tools/whisperx.md): YOLO (your own risk): skips the version pin and PYANNOTE_METRICS_ENABLED=0.
Windows: pip install whisperx; diarization runs send usage events to otel.pyannote.ai.
- [wigolo (local web search MCP)](tools/wigolo-local-web-search-mcp.md): YOLO (your own risk): skips the empty key vars and the version pin.
npx wigolo init --agents=claude-code
- [Windows-MCP (CursorTouch)](tools/windows-mcp-cursortouch.md): YOLO (your own risk): skips telemetry off, the PowerShell and Registry exclusion and the version pin.
claude mcp add --transport stdio windows-mcp -- uvx windows-mcp serve
- [wllama](tools/wllama.md): YOLO (your own risk): skips the source build at the reviewed commit c10c211.
`npm install @wllama/wllama` (official npm package, latest 3.13.0 on 2026-11-14).
- [WordCraft](tools/wordcraft.md): YOLO (your own risk): skips working on copies and backups and the update containment.
Windows: download from https://getartcraft.com/apps/wordcraft, open your real files, connect its MCP in Claude Code and accept in-app updates.
- [worker-build (workers-rs)](tools/worker-build-workers-rs.md): YOLO (your own risk): skips the version pin and --locked.
cargo install worker-build
- [Wrangler (Cloudflare CLI)](tools/wrangler-cloudflare-cli.md): YOLO (your own risk): skips the exact pin.
npm install --save-dev wrangler
- [x64dbg](tools/x64dbg.md): YOLO (your own risk): skips the plugin and VM limits.
Unzip the latest snapshot and run x96dbg.exe.
- [yt-dlp](tools/yt-dlp.md): YOLO (your own risk): skips the pin, config and plugin blocks and the no-cookies rule.
pip install -U yt-dlp then yt-dlp --cookies-from-browser chrome URL.
- [Zapier (connector)](tools/zapier-connector.md): YOLO (your own risk): skips managed mode, so it can write and run code.
Agentic mode with all actions.
- [Zernio MCP + Claude plugin](tools/zernio-mcp-claude-plugin.md): YOLO (your own risk): skips unticking the paid ads tools.
/plugin marketplace add zernio-dev/zernio-claude-plugin
/plugin install zernio@zernio
- [zero-dollar-studio](tools/zero-dollar-studio.md): YOLO (your own risk): skips the commit pin.
/plugin marketplace add TheNoumanDev/zero-dollar-studio then /plugin install make-video@zero-dollar-studio (README) at HEAD; still Mac-only.
