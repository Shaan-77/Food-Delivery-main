# ER-075 UAT fixture

Minimal repo for ER-075 pass/block testing with `fm1_er075_required_test_profiles.json` (`artifacts/test-results/test-results-python.xml`).

## One-time setup

1. `X:\ZeroUI\dev\ide\er_evaluation_control.json` must enable `ER-075` (already set for UAT).
2. Install VSIX: `src\IDE\vscode_extension\zeroui-extension-1.0.21.vsix` → Reload Window.
3. Open **this folder** in VS Code (`tools\er075-uat-fixture`).
4. Create venv and install pytest:

```powershell
cd A:\ZeroUI_UAT\ZeroUI5.0_UAT\tools\er075-uat-fixture
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

Open **only this folder** as the VS Code workspace root (not the whole ZeroUI repo), so pytest and ER-075 scan the correct tree.

5. Optional (avoids 10s artifact freshness window):

```powershell
$env:ZEROUI_ER075_TRUSTED_PROVENANCE = "1"
```

## Pass → block → pass → block

| Step | Command | Then in VS Code | Expected |
|------|---------|-----------------|----------|
| 1 PASS evidence | `.\scripts\write-er075-junit-evidence.ps1 -Mode pass` | Check Current Context | Pill **ZeroUI: Ready** |
| 2 BLOCK evidence | `.\scripts\write-er075-junit-evidence.ps1 -Mode block` | Check Current Context | ER-075 **blocked**, deny card |
| 3 PASS again | `.\scripts\write-er075-junit-evidence.ps1 -Mode pass` | Check Current Context | **Ready** again |
| 4 BLOCK again | `.\scripts\write-er075-junit-evidence.ps1 -Mode block` | Check Current Context | **Blocked** again |

Saving `tests\test_calculator.py` (with ER-075 enabled) also debounces **Check Current Context** instead of the FM1-F-40 save probe.
