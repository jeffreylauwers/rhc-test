## Voorstel 3: 'OKLCH' kleuropties gekoppeld aan basis-tokens van NL Design System

### Brand tokens

Op basis van de 'nieuwe' en 'DUO' kleuropties hebben we een nieuwe opzet voor de Brand tokens gemaakt. Hierbij zijn de basiskleuren (lintblauw, hemelblauw, robijnrood, etc.) omgezet van hex waarden naar [OKLCH](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/color_value/oklch). Daarna is er per basiskleur een kleurschaal opgestelt die geschikt is voor digitale uitingen in light en darkmode en voldoet aan alle contrasteisen van NL Design System.

<img width="3512" height="6036" alt="Visuele weergave van Brand tokens voor kleur op basis van OKLCH kleuropties. Komt overeen met de json code hier direct onder." src="https://github.com/user-attachments/assets/d8213b88-78e6-45bb-9d38-9221f0b23684" />

<details>
<summary>JSON: Brand tokens voor kleur - DUO</summary>

```json
{
  "rhc": {
    "color": {
      "wit": {
        "$type": "color",
        "$value": "oklch(1 0 0)"
      },
      "cool-gray": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9842 0.0034 247.86)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9683 0.0069 247.9)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9288 0.0126 255.51)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.869 0.0198 252.89)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7107 0.0351 256.79)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5544 0.0407 257.42)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4455 0.0374 257.28)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3717 0.0392 257.29)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2795 0.0368 260.03)"
        },
        "900": {
          "$type": "color",
          "$value": "oklch(0.2077 0.0398 265.75)"
        }
      },
      "lintblauw": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9822 0.0067 253.44)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9664 0.0108 253.44)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9287 0.0191 253.44)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8689 0.0301 253.44)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7528 0.0484 253.44)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.3762 0.0969 253.44)",
          "$description": "Basiskleur Rijkshuisstijl (#154273)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.3443 0.0911 253.44)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3096 0.0846 253.44)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.27 0.0769 253.44)"
        }
      },
      "hemelblauw": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9822 0.0089 246.59)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9669 0.0166 246.59)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9288 0.0363 246.59)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8689 0.0601 246.59)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7516 0.0971 246.59)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5662 0.1475 246.59)",
          "$description": "Basiskleur Rijkshuisstijl (#007BC7)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4715 0.123 246.59)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3774 0.0985 246.59)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2672 0.0701 246.59)"
        }
      },
      "donkerblauw": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9833 0.0088 240.39)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9663 0.0149 240.39)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9284 0.0262 240.39)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8689 0.0412 240.39)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7512 0.0666 240.39)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.4937 0.1135 240.39)",
          "$description": "Basiskleur Rijkshuisstijl (#01689B)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4238 0.0979 240.39)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3509 0.0811 240.39)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2661 0.0618 240.39)"
        }
      },
      "lichtblauw": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9814 0.011 230.01)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9652 0.0204 230.01)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9281 0.0351 230.01)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8657 0.0561 230.01)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.8088 0.0731 230.01)",
          "$description": "Basiskleur Rijkshuisstijl (#8FCAE7)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5351 0.0548 230.01)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.45 0.0485 230.01)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3644 0.0418 230.01)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2659 0.0336 230.01)"
        }
      },
      "paars": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9841 0.0075 308.6)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9686 0.0125 308.6)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9312 0.0225 308.6)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8734 0.0355 308.6)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7593 0.0575 308.6)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.3078 0.1269 308.6)",
          "$description": "Basiskleur Rijkshuisstijl (#42145F)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.2832 0.1197 308.6)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.2531 0.1107 308.6)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2179 0.0997 308.6)"
        }
      },
      "violet": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9841 0.0086 355.91)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9693 0.0167 355.91)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.934 0.0372 355.91)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8782 0.066 355.91)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7678 0.107 355.91)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.4791 0.1962 355.91)",
          "$description": "Basiskleur Rijkshuisstijl (#A90061)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4204 0.1724 355.91)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3564 0.1462 355.91)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2845 0.117 355.91)"
        }
      },
      "robijnrood": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9838 0.0082 5.2)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9688 0.016 5.2)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9348 0.0344 5.2)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8793 0.0671 5.2)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7693 0.129 5.2)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5394 0.2167 5.2)",
          "$description": "Basiskleur Rijkshuisstijl (#CA005D)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4593 0.1847 5.2)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3779 0.152 5.2)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2829 0.1141 5.2)"
        }
      },
      "roze": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9846 0.0097 342.44)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9703 0.0189 342.44)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9343 0.0432 342.44)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8803 0.0827 342.44)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7749 0.1339 342.44)",
          "$description": "Basiskleur Rijkshuisstijl (#F092CD)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5514 0.1055 342.44)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4648 0.0936 342.44)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3781 0.081 342.44)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2781 0.0653 342.44)"
        }
      },
      "rood": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9831 0.0083 29.54)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9696 0.015 29.54)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.934 0.0335 29.54)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8779 0.0651 29.54)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7684 0.1293 29.54)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5671 0.2067 29.54)",
          "$description": "Basiskleur Rijkshuisstijl (#D52B1E)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4776 0.1833 29.54)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3891 0.1586 29.54)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2837 0.1161 29.54)"
        }
      },
      "oranje": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9846 0.0087 52.91)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9681 0.0181 52.91)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9332 0.0389 52.91)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8767 0.0751 52.91)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.6656 0.1691 52.91)",
          "$description": "Basiskleur Rijkshuisstijl (#E17000)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5504 0.14 52.91)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4645 0.1182 52.91)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3754 0.0957 52.91)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2745 0.0702 52.91)"
        }
      },
      "donkergeel": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9829 0.015 79)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9673 0.0289 79)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9318 0.0614 79)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.874 0.117 79)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.8237 0.1685 79)",
          "$description": "Basiskleur Rijkshuisstijl (#FFB612)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5408 0.1125 79)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4564 0.095 79)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3707 0.0772 79)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2702 0.0565 79)"
        }
      },
      "geel": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9899 0.0252 101.29)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.981 0.0466 101.29)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9611 0.0917 101.29)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.929 0.1439 101.29)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.9018 0.1837 101.29)",
          "$description": "Basiskleur Rijkshuisstijl (#F9E11E)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5356 0.1119 101.29)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4511 0.0944 101.29)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3665 0.0767 101.29)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2684 0.0565 101.29)"
        }
      },
      "donkerbruin": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9838 0.0051 34.12)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.968 0.0085 34.12)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9308 0.0151 34.12)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8735 0.0238 34.12)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7573 0.0388 34.12)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.3863 0.0777 34.12)",
          "$description": "Basiskleur Rijkshuisstijl (#673327)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.3529 0.0729 34.12)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3162 0.0675 34.12)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2765 0.0615 34.12)"
        }
      },
      "bruin": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9837 0.0097 86.37)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9666 0.0166 86.37)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9299 0.029 86.37)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8696 0.0462 86.37)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7541 0.0744 86.37)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5679 0.1135 86.37)",
          "$description": "Basiskleur Rijkshuisstijl (#94710A)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4731 0.0969 86.37)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3792 0.0778 86.37)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2707 0.0558 86.37)"
        }
      },
      "donkergroen": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9829 0.0056 152.03)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9655 0.0095 152.03)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9279 0.0164 152.03)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.867 0.026 152.03)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7483 0.042 152.03)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.4194 0.0786 152.03)",
          "$description": "Basiskleur Rijkshuisstijl (#275937)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.3703 0.072 152.03)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3214 0.0652 152.03)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2635 0.0568 152.03)"
        }
      },
      "groen": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9812 0.0153 137.86)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9642 0.0249 137.86)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9246 0.0435 137.86)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8643 0.0675 137.86)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7441 0.1087 137.86)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5524 0.1653 137.86)",
          "$description": "Basiskleur Rijkshuisstijl (#39870C)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4587 0.1415 137.86)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3664 0.1132 137.86)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2607 0.0809 137.86)"
        }
      },
      "mosgroen": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.9835 0.0106 112.04)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9668 0.0179 112.04)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9271 0.0323 112.04)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8681 0.0503 112.04)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7499 0.0813 112.04)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5606 0.1241 112.04)",
          "$description": "Basiskleur Rijkshuisstijl (#777B00)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4686 0.1039 112.04)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3737 0.083 112.04)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2682 0.0598 112.04)"
        }
      },
      "mintgroen": {
        "50": {
          "$type": "color",
          "$value": "oklch(0.98 0.0173 171.97)"
        },
        "100": {
          "$type": "color",
          "$value": "oklch(0.9643 0.0267 171.97)"
        },
        "200": {
          "$type": "color",
          "$value": "oklch(0.9231 0.0475 171.97)"
        },
        "300": {
          "$type": "color",
          "$value": "oklch(0.8602 0.0743 171.97)"
        },
        "400": {
          "$type": "color",
          "$value": "oklch(0.7986 0.0978 171.97)",
          "$description": "Basiskleur Rijkshuisstijl (#76D2B6)"
        },
        "500": {
          "$type": "color",
          "$value": "oklch(0.5295 0.0734 171.97)"
        },
        "600": {
          "$type": "color",
          "$value": "oklch(0.4448 0.0649 171.97)"
        },
        "700": {
          "$type": "color",
          "$value": "oklch(0.3597 0.056 171.97)"
        },
        "800": {
          "$type": "color",
          "$value": "oklch(0.2623 0.0449 171.97)"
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

<img width="4888" height="8078" alt="Visuele weergave van de Common tokens voor kleur op basis van OKLCH-kleuropties in light mode. Komt overeen met de json code hier direct onder." src="https://github.com/user-attachments/assets/e7abaf6a-00c5-47ff-8726-93cff2031146" />

<details>
<summary>JSON: Common tokens voor kleur (light-mode) - OKLCH</summary>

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
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.700}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.800}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-3": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "action-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "action-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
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
          "$value": "{basis.color.disabled.color-subtle}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled.color-subtle}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.disabled.color-subtle}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.disabled.color-subtle}"
        }
      },
      "info": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.700}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.800}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "negative": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "positive": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.700}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.800}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "warning": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "highlight": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.50}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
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
          "$value": "{rhc.color.cool-gray.800}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.700}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.800}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "accent-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "accent-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "accent-3-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "action-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "action-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
          "$value": "{rhc.color.hemelblauw.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "negative-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "positive-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.groen.500}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "warning-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "highlight-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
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

<img width="4888" height="8078" alt="Visuele weergave van de Common tokens voor kleur op basis van OKLCH-kleuropties in dark mode. Komt overeen met de json code hier direct onder." src="https://github.com/user-attachments/assets/e8beb631-ed01-4229-bf9b-181c45bb292d" />

<details>
<summary>JSON: Common tokens voor kleur (dark-mode) - OKLCH</summary>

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
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.600}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.200}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.100}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "accent-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "accent-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "accent-3": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "action-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "action-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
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
          "$value": "{basis.color.disabled.color-subtle}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{basis.color.disabled.color-subtle}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{basis.color.disabled.color-subtle}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{basis.color.default.color-subtle}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{basis.color.disabled.color-subtle}"
        }
      },
      "info": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "negative": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "positive": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.400}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.300}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "warning": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        }
      },
      "highlight": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.600}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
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
          "$value": "{rhc.color.cool-gray.700}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.800}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.200}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.100}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.50}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "accent-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-3-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "action-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "action-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.100}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.200}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.300}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.600}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.700}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.500}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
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
          "$value": "{rhc.color.cool-gray.600}"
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
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.700}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "negative-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.700}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "positive-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.700}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.500}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.600}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.700}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.400}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.300}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.200}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.100}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.100}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "warning-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "highlight-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.400}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.300}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.200}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.500}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.700}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.800}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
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

---

### Rationale: Common-kleurtokens Rijkshuisstijl (OKLCH)

In deze rationale beschrijven we hoe de Brand-tokens (rhc.color._) zijn toegewezen aan de Common-tokens (basis.color._). Hierbij zijn wij uitgegaan van het volgende principe; bij een conflict in wensen krijgt voldoende kleurcontrast voorrang op de beschikbare documentatie.

<details>
<summary>Bekijk de rationale van voorstel 2: 'OKLCH' kleuropties'</summary>

### De Brand-schaal

De 18 basiskleuren van de Rijkshuisstijl zijn het uitgangspunt en staan exact in de schaal. Daaromheen is per kleur een schaal van 9 stappen berekend in OKLCH.

| Stap            | Contrast met wit                         | Waarvoor                                                             |
| --------------- | ---------------------------------------- | -------------------------------------------------------------------- |
| 50              | 1.05                                     | Subtiele achtergrond (light)                                         |
| 100 / 200 / 300 | 1.10 / 1.23 / 1.48                       | Achtergrond default, hover en active (light); lijnen en tekst (dark) |
| 400             | 2.2, of de basiskleur bij lichte kleuren | Subtiele lijn (light); tekst (dark)                                  |
| 500             | De basiskleur, of 5.1 bij lichte kleuren | Tekst, lijn en inverse vlak                                          |
| 600 / 700       | Gelijke stappen tussen 500 en 800        | Hover en active (light); achtergrond active en hover (dark)          |
| 800             | 15.1                                     | Achtergrond default (dark)                                           |

- **Waarom 9 stappen.** Elke stap heeft een taak in light of dark mode. Een tiende stap zou nergens voor nodig zijn.
- **Vaste contrastwaarden.** Dezelfde stap heeft bij vrijwel elke kleur hetzelfde contrast met wit. Daardoor werkt hetzelfde recept voor bijna alle kleuren.
- **De basiskleur staat op 500, of op 400 bij lichte kleuren.** Licht zijn lichtblauw, roze, oranje, donkergeel, geel en mintgroen. Op 400 blijft de schaal van licht naar donker lopen, en op 500 staat dan een donkerdere variant die wel leesbaar is. De basiskleur is te herkennen aan de `$description`.
- **Tint.** De kleurtoon (hue) is per kleur in elke stap gelijk. De verzadiging (chroma) neemt af naar wit en zwart, en blijft binnen sRGB.
- **Cool-gray en wit** komen uit de beschikbare documentatie, met dezelfde waarden, omgezet naar OKLCH. De lichte stappen van de kleuren sluiten daarop aan. Cool-gray heeft één stap extra: 900, voor tekst en de donkere pagina.

Uitzonderingen in de schaal:

| Kleur | Wat                                                 | Waarom                                                                         |
| ----- | --------------------------------------------------- | ------------------------------------------------------------------------------ |
| Geel  | Stap 50 t/m 300 zijn lichter dan bij andere kleuren | De basiskleur is zelf al heel licht (1.33 met wit)                             |
| Paars | Stap 800 is donkerder (17.97 met wit)               | De basiskleur is al bijna 15.1, er bleef geen ruimte over voor hover en active |

### Waar de basiskleur staat

| Kleuren                                                         | Light: `color-default` | Light: `border-default` | Light: `inverse.bg-default` | Dark                                     |
| --------------------------------------------------------------- | ---------------------- | ----------------------- | --------------------------- | ---------------------------------------- |
| Lintblauw, donkerblauw, paars, violet, donkerbruin, donkergroen | Ja                     | Ja                      | Ja                          | Als tekst op de lichte inverse           |
| Robijnrood                                                      | Ja                     | Ja                      | Ja                          | `inverse.bg-default`                     |
| Rood                                                            | Ja                     | Ja                      | Ja                          | `border-default` en `inverse.bg-default` |
| Hemelblauw, groen, bruin, mosgroen                              | Nee, 600               | Ja                      | Ja                          | `border-default` en `inverse.bg-default` |
| Lichtblauw, roze, oranje, donkergeel, geel, mintgroen           | Nee, 500               | Nee, 500                | Ja                          | Alle drie                                |

De basiskleur staat dus bij alle 18 kleuren op `inverse.bg-default` in light mode. Waar het op de andere plekken niet lukt:

- **Hemelblauw, groen, bruin en mosgroen** halen op wit net 4.5:1 (4.51 tot 4.55). Op elke getinte achtergrond zakken ze eronder: hemelblauw haalt 4.09 op stap 100.
- **De lichte kleuren** halen als tekst of lijn op stap 100 de eis niet: donkergeel haalt 1.59.

### Hoe deze set zich verhoudt tot de eerdere kleuropties

Met alle drie de sets zijn de Common-tokens zo in te vullen dat ze aan de contrasteisen voldoen. Ze verschillen in hoe dat lukt. De cijfers gaan over alle 18 kleuren.

|                                                                                              | Nieuwe kleuropties    | DUO-kleuropties              | Deze set (OKLCH)      |
| -------------------------------------------------------------------------------------------- | --------------------- | ---------------------------- | --------------------- |
| Stappen per kleur                                                                            | 11                    | 10                           | 9                     |
| Basiskleuren gelijk aan de Rijkshuisstijl                                                    | Alle                  | Alle, behalve groen          | Alle                  |
| Basiskleur op `color-default`, `border-default` en `inverse.bg-default`, light en dark samen | 48 van de 108 plekken | 48 van de 108 plekken        | 67 van de 108 plekken |
| Contrast van de lichtste achtergrondtint (tint 1 of stap 100) met wit                        | 1.05 tot 1.34         | 1.05 tot 1.34                | 1.05 tot 1.11         |
| Light: `bg-subtle` verschilt van `bg-default`                                                | Nee                   | Ja                           | Ja                    |
| Dark: achtergrond in de eigen kleur                                                          | Alle kleuren          | 13 kleuren, de rest is grijs | Alle kleuren          |
| Tinten zoals in de beschikbare documentatie                                                  | Ja                    | Grotendeels                  | Nee, opnieuw berekend |

De eerste twee sets gaan uit van een bestaand palet, waar de contrasteisen achteraf op zijn toegepast. Bij deze set zijn de eisen het vertrekpunt van de schaal. Daar staat tegenover dat de tinten nieuw zijn en nog afgestemd moeten worden met de beheerders van de Rijkshuisstijl.

### Het recept voor de Common-tokens

De 18 kleuren volgen drie recepten. Welk recept een kleur volgt, hangt af van hoe licht of donker de basiskleur is. Wijkt een kleur in een tabel af, dan staat dat eronder bij de uitzonderingen.

| Kolom         | Kleuren                                                           | Gebruikt in de basisset voor                                 |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------------------ |
| Kleur         | Hemelblauw, robijnrood, rood, bruin, groen en mosgroen            | `info` (hemelblauw), `negative` (rood) en `positive` (groen) |
| Donkere kleur | Lintblauw, donkerblauw, paars, violet, donkerbruin en donkergroen | `accent-*`, `action-*` en `selected` (lintblauw)             |
| Lichte kleur  | Lichtblauw, roze, oranje, donkergeel, geel en mintgroen           | `warning` en `highlight` (donkergeel)                        |
| Cool-gray     | De grijstinten                                                    | `default` en `disabled`                                      |

Deze indeling gaat alleen over contrast. Het is niet de indeling in donkere, midden en lichte kleuren uit de beschikbare documentatie.

G = cool-gray. Een getal zonder letter is een stap van de kleur zelf. **Vet** is de basiskleur. Staat er één waarde bij default, hover en active, dan is die voor alle drie gelijk. De kleuren die niet in de basisset zitten, zijn uitgewerkt voor `accent-2`.

#### Light

| Token                           | Kleur               | Donkere kleur       | Lichte kleur    | Cool-gray          |
| ------------------------------- | ------------------- | ------------------- | --------------- | ------------------ |
| bg-document                     | wit                 | wit                 | wit             | wit                |
| bg-subtle                       | 50                  | 50                  | 50              | G50                |
| bg-default / hover / active     | 100 / 200 / 300     | 100 / 200 / 300     | 100 / 200 / 300 | G100 / G200 / G300 |
| border-subtle                   | 400                 | 400                 | **400**         | G300               |
| border-default / hover / active | **500** / 600 / 700 | **500** / 600 / 700 | 500 / 600 / 700 | G500 / G600 / G700 |
| color-default / hover / active  | 600 / 700 / 800     | **500** / 600 / 700 | 500 / 600 / 700 | G700 / G800 / G900 |
| color-subtle                    | 600                 | **500**             | 500             | G600               |
| color-document                  | G900                | G900                | G900            | G900               |

Uitzonderingen:

| Kleur              | Verschil met de eigen kolom  |
| ------------------ | ---------------------------- |
| Robijnrood en rood | Zoals de kolom Donkere kleur |

#### Light inverse

| Token                           | Kleur               | Donkere kleur       | Lichte kleur        | Cool-gray          |
| ------------------------------- | ------------------- | ------------------- | ------------------- | ------------------ |
| bg-document                     | **500**             | **500**             | **400**             | G800               |
| bg-subtle                       | 600                 | 600                 | 300                 | G900               |
| bg-default / hover / active     | **500** / 600 / 700 | **500** / 700 / 800 | **400** / 300 / 200 | G700 / G800 / G900 |
| border-subtle                   | 400                 | 400                 | 500                 | G500               |
| border-default / hover / active | 300 / 200 / 100     | 300 / 200 / 100     | 700 / 800 / 800     | G300 / G200 / G100 |
| color-default / hover / active  | wit                 | wit                 | G900                | wit                |
| color-subtle                    | wit                 | 200                 | 800                 | G300               |
| color-document                  | wit                 | wit                 | G900                | wit                |

Uitzonderingen:

| Kleur                 | Verschil met de eigen kolom                      |
| --------------------- | ------------------------------------------------ |
| Robijnrood en rood    | color-subtle: 100                                |
| Donkerblauw en violet | Zoals de kolom Kleur, maar met color-subtle: 100 |

#### Dark

| Token                           | Kleur               | Donkere kleur   | Lichte kleur        | Cool-gray          |
| ------------------------------- | ------------------- | --------------- | ------------------- | ------------------ |
| bg-document                     | G900                | G900            | G900                | G900               |
| bg-subtle                       | 800                 | 800             | 800                 | G800               |
| bg-default / hover / active     | 800 / 700 / 600     | 800 / 700 / 600 | 800 / 700 / 600     | G800 / G700 / G600 |
| border-subtle                   | 600                 | **500**         | 500                 | G600               |
| border-default / hover / active | **500** / 400 / 300 | 400 / 300 / 200 | **400** / 300 / 200 | G400 / G300 / G200 |
| color-default / hover / active  | 400 / 300 / 200     | 400 / 300 / 200 | **400** / 300 / 200 | G200 / G100 / G50  |
| color-subtle                    | 400                 | 400             | **400**             | G300               |
| color-document                  | G50                 | G50             | G50                 | G50                |

Uitzonderingen:

| Kleur      | Verschil met de eigen kolom                                                                                                              |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Robijnrood | Zoals de kolom Donkere kleur                                                                                                             |
| Paars      | bg-subtle: 600; bg-default / hover / active: 600 / **500** / **500**; color-default / hover / active: 300 / 200 / 200; color-subtle: 300 |

#### Dark inverse

| Token                           | Kleur               | Donkere kleur       | Lichte kleur        | Cool-gray          |
| ------------------------------- | ------------------- | ------------------- | ------------------- | ------------------ |
| bg-document                     | 600                 | 100                 | **400**             | G700               |
| bg-subtle                       | 700                 | 200                 | 300                 | G800               |
| bg-default / hover / active     | **500** / 600 / 700 | 100 / 200 / 300     | **400** / 300 / 200 | G500 / G600 / G700 |
| border-subtle                   | 400                 | 400                 | 500                 | G400               |
| border-default / hover / active | 300 / 200 / 100     | **500** / 600 / 700 | 700 / 800 / 800     | G200 / G100 / G50  |
| color-default / hover / active  | wit                 | **500** / 600 / 700 | G900                | wit                |
| color-subtle                    | 100                 | **500**             | 800                 | G300               |
| color-document                  | wit                 | G900                | G900                | wit                |

Geen uitzonderingen.

### Waar en waarom we afwijken van de beschikbare documentatie

| Keuze                                                                               | Waarom                                                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Eigen tinten en donkere stappen** in plaats van de tinten en schaduwtinten        | Zo heeft elke stap een voorspelbaar contrast en een taak in light of dark mode. De basiskleuren en grijstinten zijn niet veranderd.                                                                                                             |
| **Light: een donkere stap als tekstkleur** bij info, positive, warning en highlight | Volgens de beschikbare documentatie zijn donkere tinten voor states. De basiskleur haalt hier geen 4.5:1.                                                                                                                                       |
| **Inverse van donkergeel wordt lichter bij hover en active**, niet donkerder        | De tekst is donker. Met een lichter vlak wordt het contrast hoger, en dat werkt voor alle lichte kleuren, ook oranje.                                                                                                                           |
| **Dark: basiskleur niet op 90% opacity**                                            | Een verwijzing naar een Brand-token kan geen opacity meegeven; dat zou een vaste waarde worden. Grote vlakken van info, positive en negative (`*-inverse.bg-document`) gebruiken daarom de donkerdere stap 600. Donkergeel houdt de basiskleur. |
| **Dark: `default.bg-subtle` is G800**, niet G900                                    | Strikt omdraaien (50 wordt 900) geeft dezelfde kleur als `bg-document`. Navigatiebalk en alleen-lezen-velden vallen dan weg.                                                                                                                    |
| **Dark: `default-inverse` blijft een donker vlak met witte tekst**                  | Dit token vult ook de backdrop. Omgedraaid zou die in dark mode licht oplichten.                                                                                                                                                                |

### Keuzes die direct uit de beschikbare documentatie komen

| Keuze                                                                             | Waarom                                                                                                           |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Light: hover en active van de lintblauwe knop zijn 700 en 800**                 | Deze stappen hebben hetzelfde contrast als schaduwtint 4 en 3 in de knoppen van de beschikbare documentatie.     |
| **`warning-inverse` en `highlight-inverse`: donkergeel met donkere tekst**        | Donkergeel is een lichte kleur; daar hoort lintblauw of G900 op.                                                 |
| **Dark: accent-, action- en selected-inverse zijn stap 100 met lintblauwe tekst** | Zo toont de beschikbare documentatie lintblauwe knoppen in dark mode. Lintblauw zelf heeft 1.75:1 met de pagina. |

### Eigen kleuren per organisatie

Rijksorganisaties mogen naast lintblauw eigen kleuren gebruiken. Daarom verwijzen `accent-1`, `accent-2`, `accent-3`, `action-1` en `action-2` (en hun inverse-varianten) elk rechtstreeks naar lintblauw, en niet naar elkaar. Standaard zien ze er dus hetzelfde uit, maar een organisatie kan ze los van elkaar instellen.

- **`accent-2` en `accent-3`** zijn de plek voor eigen kleuren van de organisatie, bijvoorbeeld in vlakken of om iets uit te lichten. Voor `accent-2` is elke kleur uitgewerkt in `rhc-accent-2--oklch.zip`.
- **`action-1`** kleurt de knoppen en **`action-2`** de links. Een andere kleur op `accent-2` verandert die dus niet. Wil een organisatie ook gekleurde knoppen, dan is dat een aparte, bewuste keuze.

| Type organisatie                                 | Kleurgebruik volgens de beschikbare documentatie                   | Invulling                                             |
| ------------------------------------------------ | ------------------------------------------------------------------ | ----------------------------------------------------- |
| Type 1: Wetgevend (ministeries en agentschappen) | Lintblauw, met een klein aandeel accentkleur                       | `accent-2` = accentkleur                              |
| Type 2: Uitvoerend (uitvoeringsorganisaties)     | Lintblauw en een primaire kleur, met een klein aandeel accentkleur | `accent-2` = primaire kleur, `accent-3` = accentkleur |

Een eigen kleur moet aan dezelfde contrasteisen voldoen, in light en dark mode.

### Overige keuzes

- **Dark: `bg-subtle` is gelijk aan `bg-default`.** Een aparte kleur zou een extra stap kosten voor een verschil dat nauwelijks zichtbaar is.
- **`action-2` is lintblauw.** Dit token kleurt de links, en die zijn in de beschikbare documentatie lintblauw.
- **`selected` verwijst naar `accent-1`.** Een geselecteerd element volgt zo altijd de hoofdkleur.
- **`warning` en `highlight` zijn bewust gelijk**: beide donkergeel. Ze verwijzen elk zelf naar Brand-tokens, zodat je er later één kunt wijzigen.

## Contrast

Per modus zijn 202 combinaties uit de NL Design System-eisen doorgerekend; alle halen de norm. Daarnaast halen overal 4.5:1:

- `color-document` en `color-subtle` op het eigen `bg-document`;
- gewone tekst en links op de `bg-default` van elke familie.

|       | Laagste tekst (eis 4.5)            | Laagste lijn (eis 3)                |
| ----- | ---------------------------------- | ----------------------------------- |
| Light | 4.51, `info-inverse.color-default` | 3.04, `info-inverse.border-default` |
| Dark  | 4.51, `info-inverse.color-default` | 3.00, `negative.border-default`     |

Niet meegeteld: de lijnen van `disabled` en `disabled-inverse`. Die halen geen 3:1; WCAG stelt die eis niet aan uitgeschakelde elementen. De tekst van `disabled` haalt wel 4.5:1.

Let op in gebruik: een donkergeel vlak heeft 1.76:1 met wit. Gebruik je `warning-inverse` voor een knop, geef die dan een outline, zoals de beschikbare documentatie vraagt.

</details>
