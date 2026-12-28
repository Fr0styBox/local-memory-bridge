# First Windows trial

Use Windows and Python 3.12 or newer. Start with synthetic data in a new folder. This prerelease uses current-user Windows DPAPI for production keys. A Python wheel contains Python code, not a standalone Windows executable.

## Source installation

```powershell
git clone https://github.com/zeyadelshreef99/local-memory-bridge.git
cd local-memory-bridge
python --version
python scripts/bootstrap.py
python scripts/run.py local_memory_bridge.demo
```

Keep the same Windows account for initialization and retrieval. The bootstrap script installs dependencies in this checkout's `.venv`, using the Python interpreter you selected. It does not change global Python packages.

Expected final line:

```text
PASS: temporary vault removed; demo complete
```

Four real CLI subprocesses initialize a temporary encrypted vault, save a synthetic decision, retrieve it, and search a different project. The temporary vault is then deleted. The default vault, source histories and client settings are not used. This is a CLI trial, not evidence of a tool call inside an installed assistant.

## Wheel installation

1. Create a new, empty folder for this trial.
2. Download `local_memory_bridge-0.1.0rc1-py3-none-any.whl` and `SHA256SUMS.txt` from the [release](https://github.com/zeyadelshreef99/local-memory-bridge/releases/tag/v0.1.0rc1) into that folder.
3. Compare the wheel's hash with the line for that exact filename in `SHA256SUMS.txt`:

```powershell
Get-FileHash .\local_memory_bridge-0.1.0rc1-py3-none-any.whl -Algorithm SHA256
```

4. Install into a new environment and run the same demo:

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install .\local_memory_bridge-0.1.0rc1-py3-none-any.whl
.\.venv\Scripts\python.exe -m local_memory_bridge.demo
```

Dependencies are downloaded from PyPI during installation. The wheel itself is downloaded from this project's GitHub release; the project is not claimed to be on PyPI yet. The wheel has a portable Python tag, but production key handling and this demo require Windows.

## تجربة البحث بالعربية في PowerShell

بعد تثبيت حزمة `.whl` في الخطوة السابقة، افتح PowerShell 7.4 أو أحدث في مجلد
التجربة نفسه. تنشئ الأوامر خزنة مؤقتة مستقلة وتحفظ فيها جملة تجريبية واحدة.
يستخدم كل من PowerShell وPython ترميز UTF-8 لنقل النص العربي عبر الأنبوب.

```powershell
$trial = [IO.Directory]::CreateTempSubdirectory('lmb-ar-')
$python = '.\.venv\Scripts\python.exe'
$cli = '-X', 'utf8', '-m', 'local_memory_bridge.cli', '--vault', (Join-Path $trial.FullName 'vault'), '--project', 'demo-ar'
& $python @cli init
& {
    $OutputEncoding = [Text.UTF8Encoding]::new($false)
    'اخترنا اللون الأزرق لشعار المشروع' | & $python @cli save --kind decision
}
(& $python @cli search 'شعار' | ConvertFrom-Json).records.Count
(& $python @cli search 'الأزرق' | ConvertFrom-Json).records.content
(& $python @cli search 'المشروع الأزرق' | ConvertFrom-Json).records.Count
(& $python @cli search 'المشروع الأحمر' | ConvertFrom-Json).records.Count
$trial.FullName
```

يعرض البحث عن «شعار» صفرًا لأنها جزء من كلمة «لشعار». أما البحث عن
«الأزرق» فيعيد الجملة كاملة. يعيد البحث عن «المشروع الأزرق» نتيجة واحدة
رغم اختلاف ترتيب الكلمتين، ويعيد «المشروع الأحمر» صفرًا لغياب كلمة «الأحمر».
يشترط البحث وجود كل الكلمات كاملة في السجل نفسه، ولا يبحث عن تشابه المعنى.

يعرض السطر الأخير مسار مجلد التجربة. بعد التحقق من النتائج، احذف هذا المجلد
المؤقت وحده. اختُبرت الأوامر على Windows باستخدام PowerShell 7.7.0 وPython
3.12.16 والإصدار `0.1.0rc1`.

## After the demo

The demo removes its temporary vault. For a persistent vault and client configuration, follow [Install and initialize](../README.md#install-and-initialize) and [Connect clients](../README.md#connect-clients). Configuration preview does not apply changes; application reload and an actual tool call must be verified separately.

## Tell us what happened

[Open a trial report](https://github.com/zeyadelshreef99/local-memory-bridge/issues/new?template=trial_report.yml) with:

- Windows and Python versions, plus package version `0.1.0rc1`.
- Source or wheel installation, and whether the final PASS line appeared.
- The step that failed and a minimal synthetic reproduction.
- Which client or workflow you wanted to use next.

Remove personal paths, account names, conversation text, credentials and medical information from public reports. Security findings belong in [SECURITY.md](../SECURITY.md).

## Reproduce the published animation

In a source checkout with dependencies installed:

```powershell
python scripts/run.py local_memory_bridge.demo --record demo-evidence.json
```

The destination must not exist. The evidence contains only this demo's synthetic CLI responses and no vault path. `docs/demo-run.json` is the run used for the published animation. Its frame durations are chosen for readability rather than represented as execution timings.
