# InfScale

InfScale greatly expands the creature editor's part scaling range, letting parts
shrink to zero and grow to the largest finite single-precision floating-point
value supported by the game. This is effectively unbounded for normal editing,
but is not literal mathematical infinity.

## Requirements

- Universal Property Enhancer (UPE)

Without UPE, the global part-scale overrides in this mod are not applied. Very
large creations may exceed Spore's normal save limits; use force save if needed.

You can download the mod in the Releases page.

## Build

Open this project in SporeModder FX and choose **File > Pack mod**. The package
name is `InfScale.package`; the project config writes it to
`C:\users\steamuser\Downloads`.

## Test

Launch Spore and choose **Create > Creature**. In the Creature Editor, add a
part and scale it well beyond the normal editor limits — both smaller and
larger — then save and reopen the creature to check that the extreme scales
persist.

## License

MIT for all original files. Spore/EA assets remain © EA and are not covered by
this license.

## AI Usage Disclosure

AI was used to help debug and write small parts of this codebase. You can check the commit history for more information.

All AI models were run locally through GitHub Copilot Chat in Visual Studio Code (VS Code), so no prompts or code were sent to cloud-hosted models.
