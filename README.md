<div align="center">

# Python · Two Web Scraping Studies

![Python](https://img.shields.io/badge/Python-2E6795?style=flat-square) ![Beautiful Soup](https://img.shields.io/badge/Beautiful%20Soup-343F50?style=flat-square) ![PySimpleGUI](https://img.shields.io/badge/PySimpleGUI-485767?style=flat-square)

**Two approaches to reading structured information from web pages, with a desktop currency lookup and a Hebrew sports schedule.**

[Currency lookup](cm.py) · [Broadcast schedule](st.py)

</div>

## Choose a script

| Script | Input | Output |
| --- | --- | --- |
| [st.py](st.py) | The broadcast schedule page | Hebrew channel, event and time listings in the terminal |
| [cm.py](cm.py) | A currency name or a preset button | A desktop result with a shekel conversion option |

## Start with the schedule

Use Python 3 in a virtual environment. On Windows, run these commands in the repository folder.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install beautifulsoup4
.\.venv\Scripts\python.exe st.py
```

The script reads channel, event, time and date cells separately. It advances to the next date when the time rolls back. If the output is empty, compare the four CSS class selectors in [st.py](st.py) with the current page markup.

## Explore the desktop lookup

[cm.py](cm.py) also needs a compatible installation of **PySimpleGUI**. Run `python cm.py` in that environment, choose a preset such as **Bitcoin** or type a name, then use the **₪** button for the conversion.

The name lookup converts spaces to hyphens to form a market path. For example, `Bitcoin Cash` becomes `bitcoin-cash`. Both exercises rely on the source websites’ HTML structure, so their results may change as those sites evolve.
