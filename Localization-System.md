# How to use localisation system

The system is nothing fancy and easy to manage. Don't expect grandeur.

## Localising `TMPro` Texts

In order to localise a hard-set `TMPro` text, find the desired `TMPro` component and add the script `LocalizedTMPro`.
This `Monobehaviour` includes all you need to localize this specific `TMPro` component.

To add a localization, just create a new `Array` element in the newly added `LocalizedTMPro` component and set the respective values.

An example of a Localized `TMPro` below:

<img width="394" height="903" alt="image" src="https://github.com/user-attachments/assets/d0574014-97d3-43ce-8227-db2582ac25c0" />

## Localising `Image` Sprites

To localise an `Image` sprite, locate the target `UnityEngine.UI.Image` component and attach the `LocalizedImage` script.

This `MonoBehaviour` handles sprite switching based on the active language. It works similarly to `LocalizedTMPro`, but instead of text, it updates the image sprite.

To add localised sprites, simply expand the newly added `LocalizedImage` component and insert a new element into the `Localizations` Array and set the respective `Sprite`-`Language` variables. Each element should correspond to a specific language and its associated sprite.

An example of a Localized Image component below:

<img width="394" height="608" alt="image" src="https://github.com/user-attachments/assets/f890cdf8-03c2-48f9-8825-280d870b30bb" />

## Localising Hard-coded text