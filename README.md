# ios-shortcuts

## Audio
### [Shazam](https://www.icloud.com/shortcuts/5ed555adc79942bb898326e653010937)
- Shazam Music Discovery
### [Audio Ripper](https://www.icloud.com/shortcuts/1d43d97c49b5469aab3cc02624fe221b)

## Image
### [Pixelate Image](https://www.icloud.com/shortcuts/8aa59f010ee04cfea31a698663a40254)
### [Combine Images](https://www.icloud.com/shortcuts/218a9e936b9a4c58a4e72c8c5f3d7e93)
### [Strip Metadata](https://www.icloud.com/shortcuts/130a53a2f01d47a18d9c11ea9c2095d0)
### [Base64 Menu Icon](https://www.icloud.com/shortcuts/fe41b2ca59fe46a2812bd56baf893d94)
- Convert image to format for use in shortcut menu icon
### [Create Note From Picture(s)](https://www.icloud.com/shortcuts/aa5cd6003ac64a29a03c01990913fa8c)
### [Create Note From Video](https://www.icloud.com/shortcuts/9f6782cc327e418684235f64a5f857b4)


## Track Calories and Weight
### TCAW 2.0 and 3 support lib shortcuts. 4 Shortcuts that make one app.

Version 2.11 Dec 12, 2026

- Added Macros input

Version 2.1 Dec 10, 2026

- Added dynamic item creation for main menu

What this means:
  - Can now add new metric to track by adding entry to `Main Menu Dictionary` below

Minor modifications:
- Added confirmation sound when metadata is stored to file
- Added support shortcuts dictionary
- Added Get Text from input under menu selected item

### [TCAW 2.0](https://www.icloud.com/shortcuts/1a2ef993b1e14de5973e47641cbf0b4d)
- Main shortcut
### [Sub menu lib](https://www.icloud.com/shortcuts/9bd0fddb9baa40718a03e57c461b593f) *Required
- Run by TCAW 2.0 for submenu
### [Storage lib](https://www.icloud.com/shortcuts/0c3354f5aa52455682d67bd1b3bdf14b) *Required
- Target this shortcut using a daily automation to automatically save inputs to data.csv
- Not directly run from TCAW 2.0
### [Average calories lib](https://www.icloud.com/shortcuts/6bf1e0df19f2497ba2d72a181bda9aa7) *Required
- Run by Storage lib for averaging calories from data.csv
### [Weekly report](https://www.icloud.com/shortcuts/ff5b5d3a9b214fa8af97f210cfc3a9c3) *Optional
- Optional for moving last input in data.csv to a Numbers file.

*Required: TCAW 2.0 will not fully function as expected.
*Optional: Numbers file will have to be manually created to use. Not run by other shortcuts.