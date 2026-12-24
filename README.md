# Archive of the dspira-hardware repository

`WVURAIL/dspira-hardware` held the DSPIRA amplifier designs until December 23, 2026.
They are now on the `new-site` branch of `os_radio_astro_hw`.

This commit keeps the repository's complete history, 44 commits, with its branches and pull requests.
It also keeps 3 drafts and test versions that nothing uses; `git log` shows them.
Ordinary clones do not download it. To get all of it (about 10 MB):

```sh
git init dspira-hardware-archive
cd dspira-hardware-archive
git fetch https://github.com/WVURAIL/os_radio_astro_hw.git refs/archive/dspira-hardware/2026-12-23
git log FETCH_HEAD
```

| File | What it is |
| --- | --- |
| `pull-requests.json` | The pull requests, with their texts |
| `comments.json` | The comments on them |
| `commit-ids.txt` | Which commit here is which original commit. The files are identical. An email address was replaced, which gives a commit and all later ones new IDs. Commits that are not listed kept theirs |

## Browse the files

| Branch or pull request | Its files |
| --- | --- |
| `main` branch | [97f1419](https://github.com/WVURAIL/os_radio_astro_hw/tree/97f14191037619043383d408373e992b60afead8) |
| `archive/os_radio_astro_hw/2026-12-16` tag | [5cfbbb7](https://github.com/WVURAIL/os_radio_astro_hw/tree/5cfbbb74e350402967efac3e13e577319a18eb8c) |
| Pull request 1: Update pypdf requirement from <7,>=6.19.0 to >=6.21.4,<7 in /ci | [362b85c](https://github.com/WVURAIL/os_radio_astro_hw/tree/362b85cd6a62f4bf946072c227edebdab3cf760a) |
| Pull request 2: Bump actions/setup-python from 7.0.0 to 7.1.0 in the actions-minor-patch group | [a9ebabd](https://github.com/WVURAIL/os_radio_astro_hw/tree/a9ebabd7ec1d5f7039e6c328be86c1624ffcea81) |
| Pull request 3: Update pypdf requirement from <7,>=6.21.4 to >=7.0.1,<8 in /ci | [565b0fc](https://github.com/WVURAIL/os_radio_astro_hw/tree/565b0fc1915aeb67026c8f902bd25941942e337d) |
| Pull request 4: Update pypdf requirement from <7,>=6.21.4 to >=7.1.0,<8 in /ci | [2721cc3](https://github.com/WVURAIL/os_radio_astro_hw/tree/2721cc3ed7a6ff1ecbb610e63555f022ffbaaf40) |
| Pull request 5: Update pypdf requirement from <7,>=6.21.4 to >=7.1.1,<8 in /ci | [c4c356a](https://github.com/WVURAIL/os_radio_astro_hw/tree/c4c356a4e66e22baa720b1b820651f09a58c4ead) |
| Pull request 6: Update pypdf requirement from <7,>=6.21.4 to >=7.2.0,<8 in /ci | [e214a16](https://github.com/WVURAIL/os_radio_astro_hw/tree/e214a1624f974fb7d8eddc055151c6495ec658a5) |
| Pull request 7: Update pypdf requirement from <7,>=6.21.4 to >=7.3.1,<8 in /ci | [db179d6](https://github.com/WVURAIL/os_radio_astro_hw/tree/db179d6ac62aa55331a71b0571ea28c888c4ff6b) |
| Pull request 8: Update pypdf requirement from <8,>=7.3.1 to >=7.4.0,<8 in /ci | [71fe24e](https://github.com/WVURAIL/os_radio_astro_hw/tree/71fe24ec20a50813e30923dbef9b4d5abba733cf) |
| Pull request 9: Plain wording in notes and comments | [dd4184b](https://github.com/WVURAIL/os_radio_astro_hw/tree/dd4184bf1f9fcbb8aae89afc1cc97f9fc9126b8d) |
