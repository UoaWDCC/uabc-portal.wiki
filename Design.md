## Colour Palette
`primary`: ![#primary](https://via.placeholder.com/15/3767AF/000000?text=), \
`primary-foreground` ![#primary](https://via.placeholder.com/15/fafafa/000000?text=)

`secondary` ![#secondary](https://via.placeholder.com/15/dce1e9/000000?text=) \
`secondary-foreground` ![#secondary-foreground](https://via.placeholder.com/15/0d0d0d/000000?text=)

`tertiary` ![#tertiary](https://via.placeholder.com/15/58677D/000000?text=) \
`tertiary-foreground` ![#tertiary](https://via.placeholder.com/15/fafafa/000000?text=)

`neutral` ![#neutral](https://via.placeholder.com/15/d1d1d1/000000?text=)

`destructive` ![#destructive](https://via.placeholder.com/15/af3737/000000?text=) \
`destructive-foreground` ![#destructive-foreground](https://via.placeholder.com/15/fafafa/000000?text=)

## Wireframe

## Figma
https://www.figma.com/file/bVdkB0E9eImoWzV0GNOGDs/Mobile-Design?type=design&node-id=0%3A1&mode=design&t=m969ZvNf1p9qa3LM-1

### General design guidelines

Responsive breakpoints:
| Breakpoint | Size    | x-Margins | Body   |
| ---------- | ------- | ------- | ------ |
| DEFAULT    | 0-639px | 16px    | Fluid  |
| sm         | 640px+  | 32px    | Fluid  |
| md         | 768px+  | 32px    | Fluid  |
| lg         | 1024px+ | Fluid   | 840px  |
| xl         | 1280px+ | 200px   | Fluid  |
| 2xl        | 1400px+ | Fluid   | 1000px |

For most pages,

The top margin is 40px / 16px\
The bottom margin is 32px

The spacing between components is 16px, or less commonly 24px.
The height and width of elements are fixed to a 8px grid.

The inline padding for text is px-6 and py-4.

However, this may vary with across different components and pages, so please refer to the Figma design for specifics.

### Fonts
![image](https://github.com/UoaWDCC/uabc-portal/assets/119282717/013df808-17fb-4626-be9f-f1dfdbf3f29f)

Here are the list of font-presets in Figma (so far). The numbers refer to font-size/line-height, and follow the tailwind font presets.

e.g.\
`text-lg`: 18/28\
`text-base` (default): 16/24\
`text-sm`: 14/20

Also notice the font-weight, which is the same as tailwind naming. `font-normal` / `font-medium` etc.