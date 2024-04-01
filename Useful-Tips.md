## VSC

### Auto-format on save

1. Install the Prisma extenstion
2. Set VSC to auto-format Prisma files
   1. Press `Ctrl` +  `,` to open Preferences->Settings
   2. Edit the Settings file in JSON

![image](https://github.com/monello/prisma-in-60-minutes/assets/187608/bdc0ed56-2179-4d35-9a50-476c315248ba)

   iii. Add these lines to auto-format Prisma code on-save

```JSON
    "[prisma]": {
        "editor.defaultFormatter": "Prisma.prisma",
        "editor.formatOnSave": true
    },
```