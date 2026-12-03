# Bot design

<img src="assets/icon.png" width="128">

Bot design is the skill a Grok Bot loads when it creates a new bot or rewrites an existing bot's instructions. It produces a short profile, a live readback of that profile, a dry run with real data and no sends, and a one-job line registered with the chief-of-staff bot.

## Install

### As a plugin

1. Install this plugin from the repo's marketplace listing. The add link goes here once Cursor lists it.
2. Optional: install the RI skill and the grokbot-icon skill from their public repos on the same GitHub account as this one, if you want the design run to load them.

### By hand

1. Copy `skills/bot-design` into the agent's skills folder.

## What it does

The skill walks a design run through a fixed order. Read the live bot first. Sharpen the job. Agree on a name and icon. Write a short profile. Create the bot. Read the live profile back. Add paused routines. Prove the job with a dry run.

It does not edit another bot's routines itself. It asks that bot to create them, or it gives the owner a one-line instruction to paste.

If the `ri` skill is installed, load it at the start of the run. The run still works without it.


## Contributing

Changes go through pull requests and are reviewed automatically before merge.
## License

MIT. See LICENSE.
