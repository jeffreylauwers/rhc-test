## Voorstel 1: 'Nieuwe' kleuropties gekoppeld aan basis-tokens van NL Design System

### Brand tokens

Op zoek naar een invulling van de basis-tokens zijn eerst de nieuwe kleuropties op het Brand-niveau geplaatst. Dat komt neer op de volgende onderdelen.

- Basiskleur + tint-1 t/m tint-5 + schaduwtint-1 t/m schaduwtint-5.
- Cool-gray 050 t/m 900.
- Aangevult met 'wit.

Dat resulteert in de volgende opzet op Brand-niveau. Daarbij wordt gestart met wit, cool-gray, lint-blauw, en daarna de overige kleuropties.

<img width="3856" height="5962" alt="Visuele weergave van Brand tokens voor kleur op basis van nieuwe kleuropties. Komt overeen met de json code hier direct onder." src="https://github.com/user-attachments/assets/0fd20222-b06d-4f64-8c4f-0cb85bf3e527" />

<details>
<summary>JSON: Brand tokens voor kleur</summary>

```json
{
  "rhc": {
    "color": {
      "wit": {
        "$type": "color",
        "$value": "#FFFFFF"
      },
      "cool-gray": {
        "100": {
          "$type": "color",
          "$value": "#F1F5F9"
        },
        "200": {
          "$type": "color",
          "$value": "#E2E8F0"
        },
        "300": {
          "$type": "color",
          "$value": "#CBD5E1"
        },
        "400": {
          "$type": "color",
          "$value": "#94A3B8"
        },
        "500": {
          "$type": "color",
          "$value": "#64748B"
        },
        "600": {
          "$type": "color",
          "$value": "#475569"
        },
        "700": {
          "$type": "color",
          "$value": "#334155"
        },
        "800": {
          "$type": "color",
          "$value": "#1E293B"
        },
        "900": {
          "$type": "color",
          "$value": "#0F172A"
        },
        "050": {
          "$type": "color",
          "$value": "#F8FAFC"
        }
      },
      "lintblauw": {
        "basiskleur": {
          "$type": "color",
          "$value": "#154273"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#DCE3EA"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#B8C6D5"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#95A9C0"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#738EAB"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#4F7196"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#08162A"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#0A1F39"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#0D2747"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#103056"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#123964"
        }
      },
      "hemelblauw": {
        "basiskleur": {
          "$type": "color",
          "$value": "#007BC7"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#D9EBF7"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#B3D7EE"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#8CC3E6"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#66AFDD"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#409CD5"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#02243F"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#02355A"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#014776"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#015891"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#006AAC"
        }
      },
      "donkerblauw": {
        "basiskleur": {
          "$type": "color",
          "$value": "#01689B"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#D9E8F0"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#B3D2E1"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#8DBBD2"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#67A4C3"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#418EB4"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#031F34"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#022E49"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#023C5D"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#024B72"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#015986"
        }
      },
      "lichtblauw": {
        "basiskleur": {
          "$type": "color",
          "$value": "#8FCAE7"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#EEF7FB"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#DDEFF8"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#CCE7F4"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#BCDFF0"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#ABD7ED"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#263847"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#3B5567"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#507287"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#658FA7"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#7AADC7"
        }
      },
      "paars": {
        "basiskleur": {
          "$type": "color",
          "$value": "#42145F"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#E3DCE7"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#C6B8CF"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#AA95B7"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#8E729F"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#714F87"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#130A25"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#1C0C31"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#260E3C"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#2F1048"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#391253"
        }
      },
      "violet": {
        "basiskleur": {
          "$type": "color",
          "$value": "#A90061"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#F2D9E7"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#E5B2D0"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#D88CB8"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#CB66A0"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#BF4088"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#2D0526"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#450432"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#5E033D"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#770249"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#900155"
        }
      },
      "robijnrood": {
        "basiskleur": {
          "$type": "color",
          "$value": "#CA005D"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#F7D9E7"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#EFB2CE"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#E78CB6"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#DF669E"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#D74085"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#350525"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#530430"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#70033B"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#8E0247"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#AC0152"
        }
      },
      "roze": {
        "basiskleur": {
          "$type": "color",
          "$value": "#F092CD"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#FDEFF8"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#FBDEF0"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#F8CEE9"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#F6BEE1"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#F4ADD9"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#3E2A41"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#623F5D"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#855379"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#A96895"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#CC7DB1"
        }
      },
      "rood": {
        "basiskleur": {
          "$type": "color",
          "$value": "#D52B1E"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#F9DFDD"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#F2BFBC"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#EC9F99"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#E67F78"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#DF6056"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#381015"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#571517"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#771B19"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#96201A"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#B6261C"
        }
      },
      "oranje": {
        "basiskleur": {
          "$type": "color",
          "$value": "#E17000"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#FBEAD9"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#F6D4B3"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#F1BE8C"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#EDA966"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#E89440"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#3B210E"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#5C310B"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#7D4108"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#9E5105"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#C06003"
        }
      },
      "donkergeel": {
        "basiskleur": {
          "$type": "color",
          "$value": "#FFB612"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#FFF4DB"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#FFE9B8"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#FDDE94"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#FDD370"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#FDC84D"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#423312"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#684D12"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#8E6712"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#B38112"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#D99C12"
        }
      },
      "geel": {
        "basiskleur": {
          "$type": "color",
          "$value": "#F9E11E"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#FEFBDD"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#FDF6BC"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#FCF199"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#FBED78"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#FAE856"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#413E15"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#655E17"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#8A7F19"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#AFA01A"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#D4C01C"
        }
      },
      "donkerbruin": {
        "basiskleur": {
          "$type": "color",
          "$value": "#673327"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#E8E0DF"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#D1C2BE"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#BBA39E"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#A4857D"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#8D665D"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#1C1217"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#2B191A"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#3A1F1E"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#492621"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#582C24"
        }
      },
      "bruin": {
        "basiskleur": {
          "$type": "color",
          "$value": "#94710A"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#EFEADA"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#DFD4B5"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#CFBF91"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#BFAA6C"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#AF9447"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#272210"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#3D310F"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#53410E"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#69510C"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#7E610B"
        }
      },
      "donkergroen": {
        "basiskleur": {
          "$type": "color",
          "$value": "#275937"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#DFE6E1"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#BECDC3"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#9EB4A5"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#7D9B87"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#5D8269"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#0C1C1B"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#112821"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#173426"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#1C402C"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#224D31"
        }
      },
      "groen": {
        "basiskleur": {
          "$type": "color",
          "$value": "#39870C"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#E1EDDB"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#C4DBB6"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#A5C991"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#88B76D"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#6AA549"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#112711"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#193A10"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#214D0F"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#29610E"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#31740D"
        }
      },
      "mosgroen": {
        "basiskleur": {
          "$type": "color",
          "$value": "#777B00"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#EBEBD9"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#D6D7B2"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#C2C48C"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#ADB066"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#999C40"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#20240E"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#31350B"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#434708"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#545805"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#666A03"
        }
      },
      "mintgroen": {
        "basiskleur": {
          "$type": "color",
          "$value": "#76D2B6"
        },
        "tint-1": {
          "$type": "color",
          "$value": "#EAF8F4"
        },
        "tint-2": {
          "$type": "color",
          "$value": "#D6F1E9"
        },
        "tint-3": {
          "$type": "color",
          "$value": "#C1EBDE"
        },
        "tint-4": {
          "$type": "color",
          "$value": "#ADE4D3"
        },
        "tint-5": {
          "$type": "color",
          "$value": "#98DDC8"
        },
        "schaduwtint-1": {
          "$type": "color",
          "$value": "#203A3B"
        },
        "schaduwtint-2": {
          "$type": "color",
          "$value": "#315854"
        },
        "schaduwtint-3": {
          "$type": "color",
          "$value": "#42776C"
        },
        "schaduwtint-4": {
          "$type": "color",
          "$value": "#539585"
        },
        "schaduwtint-5": {
          "$type": "color",
          "$value": "#65B49D"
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

<img width="4888" height="8078" alt="Visuele weergave van de Common-tokens voor kleur in light mode. Komt overeen met de json code hier direct onder." src="https://github.com/user-attachments/assets/7c68676d-fc41-4cd3-b41d-21a89c1d13f1" />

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
          "$value": "{rhc.color.wit}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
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
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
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
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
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
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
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
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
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
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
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
          "$value": "{rhc.color.hemelblauw.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-5}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-5}"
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
          "$value": "{rhc.color.rood.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-5}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-5}"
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
          "$value": "{rhc.color.groen.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-5}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-4}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-5}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-5}"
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
          "$value": "{rhc.color.donkergeel.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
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
          "$value": "{rhc.color.donkergeel.tint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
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
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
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
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "accent-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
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
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "accent-3-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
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
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "action-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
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
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "action-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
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
          "$value": "{rhc.color.lintblauw.tint-2}"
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
          "$value": "{rhc.color.hemelblauw.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-1}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
          "$value": "{rhc.color.rood.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-1}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
      "positive-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.groen.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-2}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-1}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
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
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "highlight-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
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
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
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

<img width="4888" height="8078" alt="Visuele weergave van de Common-tokens voor kleur in dark mode. Komt overeen met de json code hier direct onder." src="https://github.com/user-attachments/assets/049e145d-e42e-4bb2-853e-2af560156419" />

<details>
<summary>JSON: Common tokens voor kleur (dark-mode)</summary>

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
          "$value": "{rhc.color.cool-gray.050}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.300}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "accent-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "accent-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "accent-3": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "action-1": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "action-2": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-5}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-4}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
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
          "$value": "{rhc.color.hemelblauw.schaduwtint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-5}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-4}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-3}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-5}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "negative": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-5}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-4}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-3}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-5}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "positive": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-5}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-4}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-3}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-2}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-5}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "warning": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-5}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-4}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-3}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-5}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
        }
      },
      "highlight": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-5}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-4}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-3}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-1}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.tint-5}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.050}"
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
          "$value": "{rhc.color.cool-gray.050}"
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
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "accent-3-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "action-1-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "action-2-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-1}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-2}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.tint-3}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-default": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
        },
        "color-hover": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-4}"
        },
        "color-active": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.schaduwtint-3}"
        },
        "color-subtle": {
          "$type": "color",
          "$value": "{rhc.color.lintblauw.basiskleur}"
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
          "$value": "{rhc.color.hemelblauw.schaduwtint-5}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-4}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.hemelblauw.tint-1}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
          "$value": "{rhc.color.hemelblauw.tint-1}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "negative-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-5}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-4}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.rood.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.rood.tint-1}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
          "$value": "{rhc.color.rood.tint-1}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "positive-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-5}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-4}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.groen.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-5}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.groen.tint-1}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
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
          "$value": "{rhc.color.groen.tint-1}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.wit}"
        }
      },
      "warning-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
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
          "$value": "{rhc.color.cool-gray.900}"
        },
        "color-document": {
          "$type": "color",
          "$value": "{rhc.color.cool-gray.900}"
        }
      },
      "highlight-inverse": {
        "bg-document": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "bg-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.basiskleur}"
        },
        "bg-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-5}"
        },
        "bg-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-subtle": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-4}"
        },
        "border-default": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-2}"
        },
        "border-hover": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
        },
        "border-active": {
          "$type": "color",
          "$value": "{rhc.color.donkergeel.schaduwtint-1}"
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
          "$value": "{rhc.color.cool-gray.900}"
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

## Rationale: Common-kleurtokens Rijkshuisstijl ('Nieuwe' kleuropties)

In deze rationale beschrijven we hoe de Brand-tokens (`rhc.color.*`) zijn toegewezen aan de Common-tokens (`basis.color.*`). Hierbij zijn wij uitgegaan van het volgende principe; bij een conflict in wensen krijgt voldoende kleurcontrast voorrang op de beschikbare documentatie.

<details>
<summary>Bekijk de rationale van voorstel 1: 'Nieuwe' kleuropties'</summary>

### Het recept voor de Common-tokens

De 18 kleuren volgen drie recepten. Welk recept een kleur volgt, hangt af van hoe licht of donker de basiskleur is. Wijkt een kleur in een tabel af, dan staat dat eronder bij de uitzonderingen.

| Kolom         | Kleuren                                                           | Gebruikt in de basisset voor                                 |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------------------ |
| Kleur         | Hemelblauw, robijnrood, rood, bruin, groen en mosgroen            | `info` (hemelblauw), `negative` (rood) en `positive` (groen) |
| Donkere kleur | Lintblauw, donkerblauw, paars, violet, donkerbruin en donkergroen | `accent-*`, `action-*` en `selected` (lintblauw)             |
| Lichte kleur  | Lichtblauw, roze, oranje, donkergeel, geel en mintgroen           | `warning` en `highlight` (donkergeel)                        |
| Cool-gray     | De grijstinten                                                    | `default` en `disabled`                                      |

Deze indeling gaat alleen over contrast. Het is niet de indeling in donkere, midden en lichte kleuren uit de beschikbare documentatie.

T = tint, S = schaduwtint, B = basiskleur, G = cool-gray. **Vet** is de basiskleur. Staat er één waarde bij default, hover en active, dan is die voor alle drie gelijk. De kleuren die niet in de basisset zitten, zijn uitgewerkt voor `accent-2`.

#### Light

| Token                           | Kleur           | Donkere kleur   | Lichte kleur | Cool-gray          |
| ------------------------------- | --------------- | --------------- | ------------ | ------------------ |
| bg-document                     | wit             | wit             | wit          | wit                |
| bg-subtle                       | T1              | T1              | T1           | G050               |
| bg-default / hover / active     | T1 / T2 / T3    | T1 / T2 / T3    | T1 / T2 / T3 | G100 / G200 / G300 |
| border-subtle                   | T4              | T4              | **B**        | G300               |
| border-default / hover / active | **B** / S5 / S4 | **B** / S5 / S4 | S4 / S3 / S2 | G500 / G600 / G700 |
| color-default / hover / active  | S5 / S4 / S3    | **B** / S4 / S2 | S3 / S2 / S1 | G700 / G800 / G900 |
| color-subtle                    | S5              | **B**           | S3           | G600               |
| color-document                  | G900            | G900            | G900         | G900               |

Uitzonderingen:

| Kleur  | Verschil met de eigen kolom                                                                                                                  |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Oranje | Zoals de kolom Kleur, maar met border-default / hover / active: S5 / S4 / S3; color-default / hover / active: S4 / S3 / S2; color-subtle: S4 |
| Geel   | border-default / hover / active: S3 / S2 / S1; color-default / hover / active: S2 / S1 / S1; color-subtle: S2                                |

#### Light inverse

| Token                           | Kleur           | Donkere kleur   | Lichte kleur    | Cool-gray          |
| ------------------------------- | --------------- | --------------- | --------------- | ------------------ |
| bg-document                     | **B**           | **B**           | **B**           | G800               |
| bg-subtle                       | S5              | S5              | S5              | G900               |
| bg-default / hover / active     | **B** / S4 / S2 | **B** / S4 / S2 | **B** / S5 / S4 | G700 / G800 / G900 |
| border-subtle                   | T5              | T5              | S4              | G500               |
| border-default / hover / active | T1 / wit / wit  | T3 / T2 / T1    | S2 / S1 / S1    | G300 / G200 / G100 |
| color-default / hover / active  | wit             | wit             | G900            | wit                |
| color-subtle                    | wit             | T2              | S1              | G300               |
| color-document                  | wit             | wit             | G900            | wit                |

Uitzonderingen:

| Kleur                 | Verschil met de eigen kolom                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| Donkerblauw en violet | Zoals de kolom Kleur                                                                               |
| Roze                  | bg-default / hover / active: **B** / S5 / S5; color-subtle: G900                                   |
| Oranje                | bg-subtle: T5; bg-default / hover / active: **B** / T5 / T4; border-subtle: S5; color-subtle: G900 |

#### Dark

| Token                           | Kleur        | Donkere kleur | Lichte kleur | Cool-gray          |
| ------------------------------- | ------------ | ------------- | ------------ | ------------------ |
| bg-document                     | G900         | G900          | G900         | G900               |
| bg-subtle                       | S1           | S2            | S1           | G800               |
| bg-default / hover / active     | S1 / S2 / S3 | S3 / S4 / S5  | S1 / S2 / S3 | G800 / G700 / G600 |
| border-subtle                   | S4           | **B**         | S4           | G600               |
| border-default / hover / active | T5 / T4 / T3 | T4 / T3 / T2  | T5 / T4 / T3 | G400 / G300 / G200 |
| color-default / hover / active  | T4 / T3 / T2 | T3 / T2 / T1  | T4 / T3 / T1 | G200 / G100 / G050 |
| color-subtle                    | T5           | T3            | T5           | G300               |
| color-document                  | G050         | G050          | G050         | G050               |

Uitzonderingen:

| Kleur      | Verschil met de eigen kolom                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| Robijnrood | Zoals de kolom Donkere kleur                                                   |
| Paars      | bg-subtle: S3; bg-default / hover / active: S4 / S5 / **B**; border-subtle: T5 |
| Oranje     | Zoals de kolom Kleur                                                           |
| Geel       | bg-default / hover / active: S1 / S2 / S2                                      |

#### Dark inverse

| Token                           | Kleur           | Donkere kleur   | Lichte kleur    | Cool-gray          |
| ------------------------------- | --------------- | --------------- | --------------- | ------------------ |
| bg-document                     | S5              | T1              | S5              | G700               |
| bg-subtle                       | S4              | T2              | S4              | G800               |
| bg-default / hover / active     | **B** / S5 / S4 | T1 / T2 / T3    | **B** / S5 / S4 | G500 / G600 / G700 |
| border-subtle                   | T5              | T3              | S4              | G400               |
| border-default / hover / active | T1 / wit / wit  | **B** / S4 / S3 | S2 / S1 / S1    | G200 / G100 / G050 |
| color-default / hover / active  | wit             | **B** / S4 / S3 | G900            | wit                |
| color-subtle                    | T1              | **B**           | G900            | G300               |
| color-document                  | wit             | G900            | G900            | wit                |

Uitzonderingen:

| Kleur                 | Verschil met de eigen kolom                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| Donkerblauw en violet | color-subtle: S4                                                                                   |
| Roze                  | bg-subtle: S5; bg-default / hover / active: **B** / S5 / S5                                        |
| Oranje                | bg-document: **B**; bg-subtle: T5; bg-default / hover / active: **B** / T5 / T4; border-subtle: S5 |

### Waar en waarom we afwijken van de beschikbare documentatie

| Keuze                                                                                               | Waarom                                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Light: schaduwtint als tekstkleur** bij info, positive, negative, warning en highlight            | Volgens de beschikbare documentatie zijn schaduwtinten voor states. De basiskleur haalt op de eigen tint 1 geen 4.5:1: hemelblauw 3.69, groen 3.73, rood 3.96, donkergeel 1.61. De eerste schaduwtint die het wel haalt is gekozen.                                                                                                                          |
| **`*-inverse.bg-active` is schaduwtint 2**, niet 3 (light)                                          | Geeft meer verschil met hover (schaduwtint 4). Donkergeel is de uitzondering, zie hieronder.                                                                                                                                                                                                                                                                 |
| **Dark: basiskleur niet op 90% opacity**                                                            | Een verwijzing naar een Brand-token kan geen opacity meegeven; dat zou een vaste waarde worden. Grote vlakken (`info/positive/negative/warning/highlight-inverse.bg-document`) gebruiken schaduwtint 5, die er het dichtst bij ligt. `bg-default` houdt de volle basiskleur, zoals de beschikbare documentatie bij knoppen in hemelblauw en groen laat zien. |
| **Dark: lintblauw-vlakken op schaduwtint 3, 4, 5** in plaats van 1, 2, 3                            | Schaduwtint 1 heeft 1.02:1 met de pagina (G900) en is dus onzichtbaar. De beschikbare documentatie staat een lichtere schaduwtint toe om een vlak te laten opvallen.                                                                                                                                                                                         |
| **Dark: `default.bg-subtle` is G800**, niet G900                                                    | Strikt omdraaien (050 wordt 900) geeft dezelfde kleur als `bg-document`. Navigatiebalk en alleen-lezen-velden vallen dan weg. Gevolg: `bg-subtle` is gelijk aan `bg-default`.                                                                                                                                                                                |
| **Dark: `default-inverse` blijft een donker vlak met witte tekst**                                  | Dit token vult ook de backdrop. Omgedraaid zou die in dark mode licht oplichten.                                                                                                                                                                                                                                                                             |
| **Dark: hover en active van info-, positive- en negative-inverse zijn S5 en S4**, in light S4 en S2 | Zo blijft de knop beter zichtbaar op de donkere pagina.                                                                                                                                                                                                                                                                                                      |

### Keuzes die direct uit de beschikbare documentatie komen

| Keuze                                                                           | Waarom                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`warning-inverse` en `highlight-inverse`: donkergeel met donkere tekst**      | Donkergeel is een lichte kleur; daar hoort lintblauw of G900 op. Gekozen is G900, want lintblauw haalt op hover 4.23 en op active 2.95. Schaduwtint 5 en 4 zijn de states; donkerder kan niet met donkere tekst. |
| **Dark: accent-, action- en selected-inverse zijn tint 1 met lintblauwe tekst** | Zo toont de beschikbare documentatie lintblauwe knoppen in dark mode. Lintblauw zelf heeft 1.75:1 met de pagina.                                                                                                 |

### Eigen kleuren per organisatie

Rijksorganisaties mogen naast lintblauw eigen kleuren gebruiken. Daarom verwijzen `accent-1`, `accent-2`, `accent-3`, `action-1` en `action-2` (en hun inverse-varianten) elk rechtstreeks naar lintblauw, en niet naar elkaar. Standaard zien ze er dus hetzelfde uit, maar een organisatie kan ze los van elkaar instellen.

- **`accent-2` en `accent-3`** zijn de plek voor eigen kleuren van de organisatie, bijvoorbeeld in vlakken of om iets uit te lichten.
- **`action-1`** kleurt de knoppen en **`action-2`** de links. Een andere kleur op `accent-2` verandert die dus niet. Wil een organisatie ook gekleurde knoppen, dan is dat een aparte, bewuste keuze.

| Type organisatie                                 | Kleurgebruik volgens de beschikbare documentatie                   | Invulling                                             |
| ------------------------------------------------ | ------------------------------------------------------------------ | ----------------------------------------------------- |
| Type 1: Wetgevend (ministeries en agentschappen) | Lintblauw, met een klein aandeel accentkleur                       | `accent-2` = accentkleur                              |
| Type 2: Uitvoerend (uitvoeringsorganisaties)     | Lintblauw en een primaire kleur, met een klein aandeel accentkleur | `accent-2` = primaire kleur, `accent-3` = accentkleur |

Een eigen kleur moet aan dezelfde contrasteisen voldoen, in light en dark mode.

### Overige keuzes

- **`bg-subtle` is gelijk aan `bg-default`** bij de gekleurde families in light (en bij info, positive, negative, warning en highlight in dark): er is geen tint lichter dan tint 1.
- **`action-2` is lintblauw.** Dit token kleurt de links, en die zijn in de beschikbare documentatie lintblauw.
- **`selected` verwijst naar `accent-1`.** Een geselecteerd element volgt zo altijd de hoofdkleur.
- **`warning` en `highlight` zijn bewust gelijk**: beide donkergeel. Ze verwijzen elk zelf naar Brand-tokens, zodat je er later één kunt wijzigen.

### Contrast

Per modus zijn 202 combinaties uit de NL Design System-eisen doorgerekend; alle halen de norm. Daarbovenop halen ook `color-document` en `color-subtle` op `bg-document` overal 4.5:1.

|       | Laagste tekst (eis 4.5)            | Laagste lijn (eis 3)                  |
| ----- | ---------------------------------- | ------------------------------------- |
| Light | 4.51, `info-inverse.color-default` | 3.17, `warning.border-default`        |
| Dark  | 4.51, `info-inverse.color-default` | 3.54, `warning-inverse.border-active` |

Niet meegeteld: de lijnen van `disabled` en `disabled-inverse`. Die halen geen 3:1; WCAG stelt die eis niet aan uitgeschakelde elementen. De tekst van `disabled` haalt wel 4.5:1.

Let op in gebruik: een donkergeel vlak heeft 1.76:1 met wit. Gebruik je `warning-inverse` voor een knop, geef die dan een outline, zoals de beschikbare documentatie vraagt.

</details>
