# MacOS-port-watch
Following the MacOS port scene

A ranking of unofficial macOS ports to other hardware: what works on each one, how many frames per second it draws, and where its code lives.

The site is two files with no build step. `index.html` holds the layout and the scoring, and `ports.json` holds the data. To run it on your computer, start `python3 -m http.server` in this folder and open the address it prints.

## Add or update a port

Edit `ports.json` and open a pull request. The easiest start is to copy an existing entry under `ports` and change it.

| Field | What goes in it |
| --- | --- |
| `id` | A short name that no other entry uses |
| `name`, `project`, `os` | The device, the port's name or author, and the macOS version |
| `platform` | One of the names in the `platforms` list |
| `kind` | `native` if Apple's kernel runs directly on the hardware, `layer` if another system runs underneath |
| `date` | When the entry was last true, as `YYYY-MM-DD`, or `null` |
| `proof` | `seen` if someone outside the project ran this version or one with the same features and speed, `older` if they ran only an older build, `code` if only the project says so and its code is public, `claim` if it's one person's word |
| `seen` | Only with `claim`: the `name` and `url` of the page where the claim was made. The label on the site links there. Use the person's own post where you can. It's the only link that may go outside GitHub |
| `f` | Each feature: `y` works, `p` partly, `n` doesn't work, `u` not stated |
| `fps` | `show` is the figure or `null`, `points` is explained below, and `what` says what was measured. Add `"bench": true` if it comes from a benchmark |
| `claim`, `confirmed`, `limits` | One or two plain sentences each |
| `github` | A list of the project's GitHub links. Leave it empty and the site says "Private build" |
| `art` | The drawing: `tablet`, `laptop`, `board`, `tower`, `mini`, `console`, `box`, `handheld` or `phone` |

For fps `points`, use 1 for 55 or more on the desktop, 0.5 for 25 to 54, 0.25 for less, and 0 if nobody measured it. A benchmark with no desktop figure gets at most 0.5. A display's refresh rate isn't an fps figure.

Please don't link to macOS downloads or other Apple files.

This project isn't connected to Apple or to any of the ports it lists.
