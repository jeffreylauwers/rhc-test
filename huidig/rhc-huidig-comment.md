## Huidige situatie waarbij is aangelosten op de basis-tokens van NL Design System

Op dit moment (14 december 2026) zijn de basis-tokens ingevuld met RHC-specifieke Brand tokens. Deze Brand tokens zijn onderverdeeld in de sets 'Light' en 'Dark'. De waarden zijn genoteerd in de [OKLCH color space](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch).

- [Permalink: Brand tokens in JSON](https://github.com/nl-design-system/rijkshuisstijl-community/blob/dcbfbd6a5b36d52ab440aac469851e713412aecf/proprietary/design-tokens/figma/figma.tokens.json#L46)
- [Permalink: Common basis-tokens in JSON](https://github.com/nl-design-system/rijkshuisstijl-community/blob/dcbfbd6a5b36d52ab440aac469851e713412aecf/proprietary/design-tokens/figma/figma.tokens.json#L2909)

### Brand tokens

<img width="3512" height="5886" alt="Visuele weergave van de Brand tokens voor kleur 'Light' zoals in de json-code hier direct onder." src="https://github.com/user-attachments/assets/584bc991-b3c5-464e-8e9a-9f6465d98aaf" />

<img width="3512" height="5886" alt="Visuele weergave van de Brand tokens voor kleur 'Dark' zoals in de json-code direct onder." src="https://github.com/user-attachments/assets/78f0feff-7517-4f98-b9f9-2a772fec6ba8" />

<details>
<summary>JSON: Brand tokens voor kleur 'Light'</summary>

```json
{
  "rhc": {
    "color": {
      "light": {
        "wit": {
          "$type": "color",
          "$value": "oklch(100% 0 0)"
        },
        "zwart": {
          "$type": "color",
          "$value": "oklch(0% 0 0)"
        },
        "cool-grey": {
          "50": {
            "$type": "color",
            "$value": "oklch(98.415% 0.00341 247.86)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(96.826% 0.00685 247.9)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(92.876% 0.01262 255.51)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(86.898% 0.01985 252.89)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(71.067% 0.03511 256.79)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(55.439% 0.04072 257.42)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(44.553% 0.03745 257.28)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(37.17% 0.03916 257.29)"
          },
          "800": {
            "$type": "color",
            "$value": "oklch(27.95% 0.03685 260.03)"
          },
          "900": {
            "$type": "color",
            "$value": "oklch(20.768% 0.03982 265.75)"
          }
        },
        "lintblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(91.254% 0.01217 247.96)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(82.048% 0.02611 250)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(72.708% 0.04031 252.01)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(63.656% 0.05353 250.5)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(53.819% 0.07031 251.25)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(37.619% 0.09695 253.44)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(30.37% 0.0676 256.1)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(28.03% 0.0577 258)"
          }
        },
        "hemelblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(93.03% 0.02517 236.84)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(86.064% 0.04976 236.19)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(79.159% 0.07586 236.92)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(72.44% 0.09931 237.91)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(66.267% 0.12087 239.6)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(56.621% 0.1475 246.59)"
          }
        },
        "donkerblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(92.214% 0.01939 230.71)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(84.583% 0.03915 228.62)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(76.667% 0.05961 229.57)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(68.848% 0.07861 231.2)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(61.393% 0.09536 232.46)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(49.37% 0.11351 240.39)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(38.54% 0.0857 238.6)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(35.32% 0.0666 242.1)"
          }
        },
        "lichtblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(97.054% 0.01097 225.98)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(94.147% 0.02265 229.08)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(91.223% 0.03362 228.33)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(88.38% 0.04367 228.77)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(85.523% 0.05526 229.82)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(80.882% 0.07312 230.01)"
          }
        },
        "paars": {
          "50": {
            "$type": "color",
            "$value": "oklch(90.322% 0.01659 313.61)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(80.331% 0.03366 311.69)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(69.878% 0.0537 311.31)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(59.433% 0.07379 311.43)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(48.725% 0.0951 311.16)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(30.782% 0.12693 308.6)"
          }
        },
        "violet": {
          "50": {
            "$type": "color",
            "$value": "oklch(90.978% 0.03308 342.99)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(82.032% 0.06897 343.04)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(73.02% 0.10691 345.11)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(64.657% 0.14449 346.37)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(57.059% 0.17678 348.88)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(47.91% 0.19619 355.91)"
          }
        },
        "robijnrood": {
          "50": {
            "$type": "color",
            "$value": "oklch(91.407% 0.0378 347.99)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(82.953% 0.07749 350.23)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(74.709% 0.12112 351.28)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(67.241% 0.1616 353.85)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(60.869% 0.19588 356.71)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(53.943% 0.21669 5.2)"
          }
        },
        "roze": {
          "50": {
            "$type": "color",
            "$value": "oklch(96.567% 0.01909 338.71)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(92.954% 0.03952 340.19)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(89.486% 0.05785 340.73)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(86.014% 0.07989 340.69)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(82.767% 0.09974 341.81)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(77.485% 0.13385 342.44)"
          }
        },
        "rood": {
          "50": {
            "$type": "color",
            "$value": "oklch(92.432% 0.02892 22.962)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(84.913% 0.05903 22.29)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(77.654% 0.09297 24.341)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(70.838% 0.12823 24.893)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(64.638% 0.161 26.992)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(56.705% 0.20669 29.543)"
          },
          "600": {
            "$type": "color",
            "$value": "#9E1B16"
          },
          "700": {
            "$type": "color",
            "$value": "#731310"
          }
        },
        "oranje": {
          "50": {
            "$type": "color",
            "$value": "oklch(94.607% 0.02922 67.463)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(89.031% 0.05798 66.118)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(83.566% 0.08766 65.585)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(78.604% 0.11599 64.327)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(73.791% 0.14021 62.24)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(66.559% 0.16914 52.908)"
          }
        },
        "donkergeel": {
          "50": {
            "$type": "color",
            "$value": "oklch(96.925% 0.0348 87.074)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(93.996% 0.06747 86.64)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(91.006% 0.0986 87.683)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(88.343% 0.12671 86.692)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(85.857% 0.14832 84.924)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(82.372% 0.1685 78.997)"
          }
        },
        "geel": {
          "50": {
            "$type": "color",
            "$value": "oklch(98.264% 0.03916 102.41)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(96.474% 0.07444 101.91)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(94.767% 0.10943 102.07)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(93.421% 0.13889 102.52)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(91.982% 0.16222 102.24)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(90.176% 0.18368 101.29)"
          }
        },
        "donkerbruin": {
          "50": {
            "$type": "color",
            "$value": "oklch(91.272% 0.00886 26.023)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(82.53% 0.01789 35.341)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(73.385% 0.02847 34.982)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(64.043% 0.0397 32.893)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(54.784% 0.05269 33.378)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(38.627% 0.0777 34.12)"
          }
        },
        "bruin": {
          "50": {
            "$type": "color",
            "$value": "oklch(93.663% 0.02192 92.512)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(87.1% 0.04183 90.262)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(80.647% 0.06495 91.487)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(73.999% 0.08378 90.368)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(67.529% 0.10169 90.165)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(56.785% 0.11349 86.368)"
          }
        },
        "donkergroen": {
          "50": {
            "$type": "color",
            "$value": "oklch(91.82% 0.01004 155.08)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(83.4% 0.02133 156.74)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(74.772% 0.03405 155.14)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(66.075% 0.04465 155.81)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(57.134% 0.05672 154.7)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(41.936% 0.07856 152.03)"
          }
        },
        "groen": {
          "50": {
            "$type": "color",
            "$value": "oklch(93.217% 0.02714 134.97)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(86.449% 0.05573 133.62)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(79.53% 0.08581 134.66)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(72.789% 0.11337 134.83)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(66.05% 0.13931 135.66)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(55.24% 0.16526 137.86)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(42.78% 0.1169 137.2)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(38.71% 0.1016 137.1)"
          }
        },
        "mosgroen": {
          "50": {
            "$type": "color",
            "$value": "oklch(93.522% 0.02386 106.85)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(86.906% 0.048 108.67)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(80.213% 0.07319 109.69)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(73.58% 0.09559 109.9)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(67.146% 0.1152 110.87)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(56.062% 0.12413 112.04)"
          }
        },
        "mintgroen": {
          "50": {
            "$type": "color",
            "$value": "oklch(96.762% 0.01565 177.09)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(93.832% 0.03166 174.3)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(90.671% 0.04698 174.46)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(87.562% 0.06195 174.17)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(84.568% 0.07554 173.42)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(79.855% 0.0978 171.97)"
          }
        }
      },
      "dark": {
        "wit": {
          "$type": "color",
          "$value": "oklch(0% 0 0)"
        },
        "zwart": {
          "$type": "color",
          "$value": "oklch(100% 0 0)"
        },
        "cool-grey": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.00341 247.86)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.00685 247.9)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.01262 255.51)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.01985 252.89)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.03511 256.79)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.04072 257.42)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(70% 0.03745 257.28)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(75% 0.03916 257.29)"
          },
          "800": {
            "$type": "color",
            "$value": "oklch(80% 0.03685 260.03)"
          },
          "900": {
            "$type": "color",
            "$value": "oklch(90% 0.03982 265.75)"
          }
        },
        "lintblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01217 247.96)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.02611 250)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.04031 252.01)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.05353 250.5)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.07031 251.25)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.09695 253.44)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(70% 0.0676 256.1)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(75% 0.0577 258)"
          }
        },
        "hemelblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.02517 236.84)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.04976 236.19)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.07586 236.92)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.09931 237.91)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.12087 239.6)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.1475 246.59)"
          }
        },
        "donkerblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01939 230.71)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.03915 228.62)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.05961 229.57)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.07861 231.2)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.09536 232.46)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.11351 240.39)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(70% 0.0857 238.6)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(75% 0.0666 242.1)"
          }
        },
        "lichtblauw": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01097 225.98)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.02265 229.08)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.03362 228.33)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.04367 228.77)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.05526 229.82)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.07312 230.01)"
          }
        },
        "paars": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01659 313.61)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.03366 311.69)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.0537 311.31)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.07379 311.43)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.0951 311.16)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.12693 308.6)"
          }
        },
        "violet": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.03308 342.99)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.06897 343.04)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.10691 345.11)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.14449 346.37)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.17678 348.88)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.19619 355.91)"
          }
        },
        "robijnrood": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.0378 347.99)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.07749 350.23)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.12112 351.28)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.1616 353.85)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.19588 356.71)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.21669 5.2)"
          }
        },
        "roze": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01909 338.71)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.03952 340.19)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.05785 340.73)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.07989 340.69)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.09974 341.81)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.13385 342.44)"
          }
        },
        "rood": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.02892 22.962)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.05903 22.29)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.09297 24.341)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.12823 24.893)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.161 26.992)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.20669 29.543)"
          }
        },
        "oranje": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.02922 67.463)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.05798 66.118)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.08766 65.585)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.11599 64.327)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.14021 62.24)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.16914 52.908)"
          }
        },
        "donkergeel": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.0348 87.074)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.06747 86.64)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.0986 87.683)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.12671 86.692)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.14832 84.924)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.1685 78.997)"
          }
        },
        "geel": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.03916 102.41)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.07444 101.91)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.10943 102.07)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.13889 102.52)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.16222 102.24)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.18368 101.29)"
          }
        },
        "donkerbruin": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.00886 26.023)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.01789 35.341)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.02847 34.982)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.0397 32.893)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.05269 33.378)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.0777 34.12)"
          }
        },
        "bruin": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.02192 92.512)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.04183 90.262)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.06495 91.487)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.08378 90.368)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.10169 90.165)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.11349 86.368)"
          }
        },
        "donkergroen": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01004 155.08)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.02133 156.74)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.03405 155.14)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.04465 155.81)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.05672 154.7)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.07856 152.03)"
          }
        },
        "groen": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.02714 134.97)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.05573 133.62)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.08581 134.66)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.11337 134.83)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.13931 135.66)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.16526 137.86)"
          },
          "600": {
            "$type": "color",
            "$value": "oklch(70% 0.1169 137.2)"
          },
          "700": {
            "$type": "color",
            "$value": "oklch(75% 0.1016 137.1)"
          }
        },
        "mosgroen": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.02386 106.85)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.048 108.67)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.07319 109.69)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.09559 109.9)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.1152 110.87)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.12413 112.04)"
          }
        },
        "mintgroen": {
          "50": {
            "$type": "color",
            "$value": "oklch(10% 0.01565 177.09)"
          },
          "100": {
            "$type": "color",
            "$value": "oklch(15% 0.03166 174.3)"
          },
          "200": {
            "$type": "color",
            "$value": "oklch(20% 0.04698 174.46)"
          },
          "300": {
            "$type": "color",
            "$value": "oklch(30% 0.06195 174.17)"
          },
          "400": {
            "$type": "color",
            "$value": "oklch(40% 0.07554 173.42)"
          },
          "500": {
            "$type": "color",
            "$value": "oklch(65% 0.0978 171.97)"
          }
        }
      }
    }
  }
}
```

</details>

---

### Common tokens (basis-tokens)

#### Light mode

<img width="4888" height="8174" alt="Visuele weergave van de Common basis-tokens voor kleur in light-mode, zoals in de json-code hier direct onder." src="https://github.com/user-attachments/assets/6b2cf919-8da7-461b-8db6-745bbc554ebd" />

<details>
<summary>JSON: Common tokens voor kleur (light-mode)</summary>

```json
{
  "basis": {
    "color": {
      "transparent": {
        "$type": "color",
        "$value": "transparent"
      },
      "default": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.100}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.800}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.900}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.700}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.900}"
        }
      },
      "accent-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.50}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.300}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.700}"
        }
      },
      "accent-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "accent-3": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "action-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "action-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-document}"
        }
      },
      "disabled": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.default.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.default.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.disabled.border-subtle}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled.border-subtle}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.disabled.border-subtle}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        }
      },
      "info": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.300}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.500}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.600}",
          "$description": "todo: RHC color scale does not provide full hemelblauw scale"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.600}",
          "$description": "todo: RHC color scale does not provide full hemelblauw scale"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.hemelblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.700}",
          "$description": "todo: RHC color scale does not provide full hemelblauw scale"
        }
      },
      "negative": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.50}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.50}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.700}"
        }
      },
      "positive": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.50}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        }
      },
      "warning": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.100}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        }
      },
      "highlight": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.50}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.100}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.50}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.300}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.bruin.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.bruin.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.bruin.500}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.bruin.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.bruin.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        }
      },
      "selected": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "default-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.600}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.cool-grey.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "accent-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.lintblauw.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "accent-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      },
      "accent-3-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      },
      "action-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      },
      "action-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-document}"
        }
      },
      "disabled-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.default-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.default-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.border-subtle}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.border-subtle}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.border-subtle}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.default-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        }
      },
      "info-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.600}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.500}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.500}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.200}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.lichtblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "negative-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.600}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.100}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.100}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.50}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.rood.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "positive-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.600}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.700}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.groen.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "warning-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkerbruin.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.300}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "highlight-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.zwart}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.light.geel.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.light.donkergeel.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.light.wit}"
        }
      },
      "selected-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      }
    }
  }
}
```

</details>

#### Dark mode

<img width="4888" height="8174" alt="Visuele weergave van de Common basis-tokens voor kleur in dark-mode, zoals in de json-code hier direct onder." src="https://github.com/user-attachments/assets/c05853ef-760c-4bcb-8581-423c2e88114f" />

<details>
<summary>JSON: Common tokens voor kleur (light-mode)</summary>

```json
{
  "basis": {
    "color": {
      "transparent": {
        "$type": "color",
        "$value": "transparent"
      },
      "default": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.100}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.800}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.900}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.700}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.900}"
        }
      },
      "accent-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.50}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.300}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.700}"
        }
      },
      "accent-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "accent-3": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "action-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "action-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.action-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.action-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.action-1.color-document}"
        }
      },
      "disabled": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.default.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.disabled.bg-default}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.default.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.disabled.border-subtle}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled.border-subtle}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.disabled.border-subtle}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        }
      },
      "info": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.300}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.500}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.600}",
          "$description": "todo: RHC color scale does not provide full hemelblauw scale"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.600}",
          "$description": "todo: RHC color scale does not provide full hemelblauw scale"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.hemelblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.700}",
          "$description": "todo: RHC color scale does not provide full hemelblauw scale"
        }
      },
      "negative": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.50}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.50}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.700}"
        }
      },
      "positive": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.50}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        }
      },
      "warning": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.100}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.100}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        }
      },
      "highlight": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.50}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.100}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.50}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.300}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.bruin.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.bruin.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.bruin.500}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.bruin.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.bruin.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        }
      },
      "selected": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1.color-document}"
        }
      },
      "default-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.600}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.cool-grey.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "accent-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.lintblauw.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "accent-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      },
      "accent-3-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      },
      "action-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      },
      "action-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.action-1-inverse.color-document}"
        }
      },
      "disabled-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.default-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.bg-default}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.default-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.border-subtle}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.border-subtle}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.border-subtle}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.default-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.disabled-inverse.color-subtle}"
        }
      },
      "info-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.600}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.500}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.500}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.200}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.lichtblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "negative-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.600}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.100}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.100}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.50}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.rood.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "positive-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.600}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.700}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.groen.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "warning-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkerbruin.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.300}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "highlight-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.zwart}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.geel.500}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.dark.donkergeel.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.dark.wit}"
        }
      },
      "selected-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-document}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-subtle}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-default}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-hover}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.bg-active}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-subtle}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-default}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-hover}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.border-active}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-default}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-hover}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-active}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.accent-1-inverse.color-document}"
        }
      }
    }
  }
}
```

</details>

**Opmerkingen uit de JSON**

- `basis.color.info.color-hover`: todo: RHC color scale does not provide full hemelblauw scale
- `basis.color.info.color-active`: todo: RHC color scale does not provide full hemelblauw scale
- `basis.color.info.color-document`: todo: RHC color scale does not provide full hemelblauw scale

**Algemene opmerkingen**

- Er is een puur zwart als optie beschikbaar. In de nieuwe richtlijnen staat dat puur zwart niet wordt gebruikt voor digitale typografie.
- De kleurgroep 'Rood' heeft in 'light' meer kleuropties dan in 'dark'.
- De 'Cool-grey' set wordt met een 'e' geschreven. In de nieuwe richtlijnen wordt 'cool-gr**a**y' gebruikt.
