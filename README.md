# SEC Entity Common Stock Shares Outstanding Viewer

This project provides a single-file responsive HTML application to visualize the maximum and minimum reported common stock shares outstanding for a given U.S. SEC CIK (Central Index Key) entity. The data is fetched directly from the SEC's EDGAR API.

## Features

*   Displays entity name, maximum, and minimum common stock shares outstanding along with their respective fiscal years.
*   Initial data fetch for Boeing (CIK: 0000012927).
*   Dynamic CIK lookup: The application can be opened with a `CIK` query parameter (e.g., `index.html?CIK=0001018724`) to fetch and display data for any specified CIK without reloading the page.
*   Responsive design using Tailwind CSS.

## Getting Started

To run this application, simply open the `index.html` file in your web browser.

### Prerequisites

No special prerequisites are needed beyond a modern web browser.

### Usage

1.  **Default View (Boeing):**
    Open `index.html` in your browser. It will automatically load and display data for Boeing (CIK: 0000012927).

2.  **Dynamic CIK Lookup:**
    To view data for a different company, append a `?CIK=<YOUR_CIK_NUMBER>` query parameter to the URL.
    Example:
    `index.html?CIK=0001018724` (for Apple Inc.)
    `index.html?CIK=0000320193` (for Microsoft Corp.)

    The page will update in-place with the new company's data.

## Technical Details

*   **Frontend:** HTML, JavaScript, Tailwind CSS (via CDN for simplicity).
*   **Data Source:** U.S. Securities and Exchange Commission (SEC) EDGAR API.
*   **Proxy:** The JavaScript code uses `https://api.allorigins.win/raw?url=` as a proxy to circumvent potential CORS (Cross-Origin Resource Sharing) restrictions when fetching data directly from the SEC API from a client-side application hosted on a different domain.

## Project Structure

*   `index.html`: The main single-page application.
*   `README.md`: This file.
*   `LICENSE`: The MIT License for this project.

## Disclaimer

This application fetches data directly from the SEC EDGAR API. While efforts are made to present the data accurately, the accuracy and completeness of the data are dependent on the source. Always refer to official SEC filings for critical financial information.

---

*Note: The attachment `uid.txt` mentioned in the original prompt is not included in this repository's structure as per the specified JSON output format, which only allows `index.html`, `README.md`, and `LICENSE`.*