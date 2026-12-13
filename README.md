# Discord Vr Status Script

## Usage Instructions

### 1. How To Enable Developer Tools on Discord

1. Click `Win + R` {run}
2. Paste `%appdata%/discord/`
3. Right Click `settings.json` and Open with notepad
4. Paste the entire script and press Enter.

```
{
"IS_MAXIMIZED": true,
"IS_MINIMIZED": false,
"WINDOW_BOUNDS": {
"x": 112,
"y": 60,
"width": 1284,
"height": 724
DANGEROUS_ENABLE_DEVTOOLS_ONLY_E NABLE_IF_YOU_KNOW_WHAT_YOURE_DOIN
G": true,
"MIN_WIDTH": 940,
"MIN_HEIGHT": 500,
"chromiumSwitches": {}
}
```
6. Open Developer Console:
   - `Ctrl + Shift + I` (Windows/Linux) or `Cmd + Option + I` (Mac)
   - Or right-click > Inspect > Console tab.
7. Change `house_id` to your preferred house (`1`, `2` or `3`).
8. Paste the entire script and press Enter.

```js
let wreq = webpackChunkdiscord_app.push([[Symbol()],{},r=>r]);
webpackChunkdiscord_app.pop();
const chunks = Object.entries(wreq.m)
const findChunkByCode = (...codes) => {
    for (let i = 0; i < chunks.length; i++) {
        const [id,func] = chunks[i]
        const chunkCode = func.toString()

        if (codes.every(code=>chunkCode.includes(code))) return wreq(id)
    }
}

const api = Object.values(findChunkByCode("HTTPUtils")).find(e=>e?.get)

api.post({url: "/hypesquad/online",body:{house_id: 1}})
```

5. Success? Refresh Discord and check your profile badges!
