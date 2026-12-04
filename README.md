## Gel Xplorer Overview

[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Version 0.4.1](https://img.shields.io/badge/version-0.4.1-blue)](analysis.py)
[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://gel-xplorer.streamlit.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Gel Xplorer is a Python application with a browser-based interface for estimating the **apparent gelation temperature** from rheology heating-ramp data — temperature (°C), storage modulus (G') and loss modulus (G"). It uses complex modulus, G* = √(G'² + G"²), and a derivative-based criterion rather than the conventional G'–G" crossover. As experimental studies increasingly generate large volumes of rheological data, manual analysis can become laborious and may introduce inconsistencies between datasets. Gel Xplorer supports analysis of multiple files and worksheets for high-throughput screening and comparative assessment of rheological behaviour across experiments.

The main program file is `app.py`. The interface runs in your web browser, while calculations run in Python. When run locally, files are processed on your computer rather than uploaded to a remote analysis server. When using the hosted Streamlit Community Cloud version, uploaded files are sent to and processed on the hosted server. Use the local installation for data that must remain on your computer.

> This estimate is intended to help identify apparent gelation temperature across different rheological responses, including data with no clear crossover or a broad, noisy one. It should not be treated as a definitive measurement of the material's physical gel point.

## Requirements

- **Python 3.12** is the recommended version for manuscript review and reproducible use.
- A modern web browser is required for the interface. The supplied `Launch.cmd` launcher is for Windows.
- The Python packages are pinned in `requirements.txt` and installed automatically by the Windows launcher.
- An internet connection is required to download dependencies. The launcher also attempts to update installation tools and check/install the pinned packages on every launch.

Newer Python versions may be compatible, provided that all pinned dependencies in `requirements.txt` support them, but compatibility has not been established and requires further testing. Use Python 3.12 for manuscript review.

## Start the app on Windows

1. Install Python 3.12. During installation, select "Add Python to PATH". Confirm that `python --version` reports Python 3.12 in a new command prompt. The separate `py` launcher is not required.
2. Download this repository using **Code → Download ZIP** and extract it, or clone it with Git. Keep all application files together; do not run the launcher from inside the ZIP archive.
3. Double-click `Launch.cmd` in the extracted folder.
4. On first launch, the launcher creates a virtual environment in `%LOCALAPPDATA%\Gel Xplorer\venv`. It then installs the pinned packages and starts Streamlit. Later launches reuse that environment and repeat the package checks/installation commands.
5. Once the browser opens, keep the command prompt window open while using the application. Closing this window will stop Gel Xplorer. If the browser does not open automatically, open the local URL printed in the console.

The launcher accepts Python 3.12 or newer, but this version check does not establish compatibility with newer releases.

## Use the hosted version
If you prefer not to install Python or run the application locally, you can access the hosted version directly through Streamlit Community Cloud:

https://gel-xplorer.streamlit.app/

The hosted version requires no installation and can be accessed from any modern web browser.

Uploaded files are processed on Streamlit Community Cloud, not solely on your computer. Do not upload confidential data unless you are authorised to use that service.

For maintainers: select Python 3.12 in the Streamlit Community Cloud deployment settings for manuscript review. The hosted Python version is managed there; it is not set by the repository's devcontainer configuration.

## Prepare your data

Upload an Excel workbook (`.xlsx`) or a UTF-8 CSV file. Each worksheet or CSV should contain temperature ramp with:

- Temperature in °C
- Storage modulus, G', in Pa
- Loss modulus, G", in Pa

Temperature should generally rise through the data. Small measurement fluctuations are allowed with a warning, but a larger drop is rejected because the analysis expects one heating ramp. G' and G" may rise or fall. The app does not sort rows or convert units. Negative modulus values receive special handling and may exclude data from the calculation. CSV files may use commas, semicolons, or tabs as delimiters.

## Analyze your data

1. Upload one or more files and select the worksheet or worksheets to analyze.
2. Check the preview. Confirm the first data row and the columns for temperature, G', and G". The app suggests these automatically, but you can change them for each worksheet.
3. Review the input summary and correct any row or column selections that do not match your data.
4. Choose the analysis settings. The defaults are a three-point moving average and a noise threshold of `0.02`, but the appropriate values depend on the datapoint density of your temperature ramp — adjust them to suit your measurement. Here, **Moving average** combines each consecutive group of the selected number of raw points into one averaged point; groups do not overlap. Set **Moving average** to `0` to disable averaging. The settings apply to all datasets; with several datasets, open **Per-dataset adjustments** to give individual datasets their own values. The app starts looking for gelation once the first derivative of log10(G*) reaches the noise threshold, then checks whether its second derivative changes from positive to negative. A threshold of `0` means the first derivative must be zero or higher; it does not turn off this step.
5. Click **Analyze**. The app displays the apparent gelation temperature and figure for each successful dataset.

## Understand and download results

- **Apparent gelation temperature:** The app reports the first qualifying positive-to-negative crossing in the second derivative of log10(G*), after the noise threshold is met. If no crossing qualifies, the result is **Not found**.
- **Moduli crossover temperature:** If present, this is shown separately and is not used to calculate the apparent gelation temperature.
- **Figure:** Shows the moduli and second derivative of log10(G*). Figure customisation changes the appearance only; it does not change the reported result.
- **Excel workbook:** Download the calculated data and summary for your datasets.
- **Figure file:** Download the figure as PNG, SVG, PDF, or HTML. PNG, SVG, and PDF export use the pinned Kaleido 0.2.1 package, which bundles its rendering engine; a separate Chrome or Edge installation is not required.

## For troubleshooting

- Check the preview and confirm the selected data row and all three columns.
- Confirm the input uses °C and Pa. Convert other units before uploading.
- Make sure the temperature values do not decrease as you move down the heating ramp.
- **Not found** means no crossing met the analysis criteria; it does not mean the temperature is zero.
- If the app does not start, check the console for an error and confirm that Python 3.12 is available through `python` and that package downloads are not blocked by your internet connection, firewall, or proxy.

## Software development

Gel Xplorer was developed under the supervision of Arif Z Nelson (Associate Professor - Singapore Institute of Technology), who contributed to the conceptualization of the analytical framework and provided scientific guidance throughout the project. Wing Shan Ko designed and implemented the software workflow, including the algorithm development, validation of the gelation temperature determination methodology against the experimental datasets, software testing, user interface development, and documentation.

## Acknowledgements
The development of Gel Xplorer was supported by:

- National Research Foundation (NRF), Prime Minister's Office, Singapore, under its Campus for Research Excellence and Technological Enterprise (CREATE) programme (Proteins4Singapore)
- Agency for Science, Technology and Research (A*STAR) through the RIE2020 Singapore Food Story R&D Programme Industry Alignment Fund Pre-Positioning grants (A21H7a0131 and H21H8a0005)
- A*STAR RIE 2025 New Zealand-Singapore Biotech in Future Foods Research Programme (R25IBIR003)
- National Research Foundation, Singapore, and the Singapore Food Agency (SFA) under the Singapore Food Story R&D 2.0 Programme Second Future Foods Main Grant Call (NRF-SFSRND2FF2-0004)

The authors also acknowledge the Bezos Earth Fund for supporting the Bezos Centre for Sustainable Protein at the National University of Singapore (NUS), and the Good Food Institute.

## Publication

If you use Gel Xplorer in your research, publications, or academic studies, please cite the following work:

Ko, W. S., Chin, T. G. J., Tang, K. Y., Chai, C. H. T., Jiang, Y., Ye, E., Du, J., & Nelson, A. Z. (2026). Practical rheology: Apparent gelation temperature metrics for enabling high-throughput screening of plant-based protein functionality [Manuscript under review].

Note: This citation will be updated upon publication with the final journal information and DOI.

## Bug reporting and feedback

For bug reporting, feature requests, or general feedback regarding Gel Xplorer, please reach out to Arif Z Nelson at arif.nelson@singaporetech.edu.sg
