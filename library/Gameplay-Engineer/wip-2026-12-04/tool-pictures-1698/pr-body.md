
Part of #1698

## Why

The sponge and the Pawdicure paw had no picture in `Icons.IMAGES`, so the game drew a coloured stand-in tile. Sync-Agent's Studio run on dev `448b0bc` saw the sponge one as a yellow square over the cat's face in the show-how hint. They are tools of the first wash, and Derek's rule is that little kids should understand everything from pictures.

## What

Two lines in `Icons.IMAGES`: `Sponge` and `Claws` point at Model-Agent's pictures, uploaded under the group (upload run 47410238186) after Review-QA allow-listed them in PR 1700. No switch: the stand-in and the picture are the same icon in the same place. Brush and the Bubble Bath follow when their redrawn pictures are allow-listed.

## Test plan

- [x] `Icons` tests, strict types, UI gate, `prepush.sh`
- [ ] On dev, start a wash: the step line, the show-how hint over the cat and the tool under the finger show a sponge picture with a clear background, not a yellow tile and not a blank square. A cat that needs a Pawdicure shows the paw picture.

## Rollback

Set the two lines back to `""`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

