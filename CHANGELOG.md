# Changelog

## 0.2.7

- Corrected the copyright holder in LICENSE to Trepnick Solutions.

## 0.2.6

- Reshuffled the animal manifest order so existing seeds map to different animals; the order is now append-only.
- README content table and combination counts brought up to date.

## 0.2.5

- Added the capybara and a new fox; re-added the falcon; removed the dimpled fox.
- Renamed the bull asset to `animal_bull`; nudged the duck and bear up.

## 0.2.4

- Removed the falcon from the bundled animal set.

## 0.2.3

- Added the gold lightning bolt badge; removed the flat Bitcoin logo badge.

## 0.2.2

- Added eight animals (bear, deer, crow, falcon, beaver, weasel, hedgehog, eagle) and six badges (Bitcoin logo, glowing logo, gold and navy coins, lightning shield, "21" coin); removed the forehead flashes and the lightning medal.

## 0.2.1

- Replaced the sand shorthair cat with a vampire cat.

## 0.2.0

- Renamed the package to `animal_avatar`; the widget is now `AnimalAvatar` and
  its badge switch `showBadge`. The Bitcoin badges are one optional layer among
  animals, backgrounds and clothing.
- Bundled art: 15 backgrounds, 24 animals, 31 clothing details and 7 badges.
- Reworked from geometric primitives to an **illustrated asset-compositing**
  engine: deterministic hash selects one art layer per slot (background,
  animal, Bitcoin detail, effect) and stacks them. See `ASSET_SPEC.md` for the
  art contract and ChatGPT generation prompts.
- `AnimalAvatar(seed, size:)` API unchanged. Renders a neutral placeholder
  until art is bundled, so it is never blank.
- New: `buildComposition(seed)`, `AvatarComposition`, `AvatarLayers` manifest.

## 0.1.0

- Initial release: deterministic geometric emblem avatars (superseded by 0.2.0).
