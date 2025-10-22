# SEC Company Shares Outstanding Viewer

This single-page application (SPA) allows you to view the maximum and minimum common stock shares outstanding for a given company, fetched directly from the SEC EDGAR API.

## Features

-   **Dynamic Data Fetching**: Retrieves company shares outstanding data for fiscal years greater than 2020.
-   **Responsive Design**: Built with Tailwind CSS for a clean and responsive user interface.
-   **Company Overview**: Displays the entity name, along with the highest and lowest reported shares outstanding.
-   **Dynamic CIK Support**: Easily switch between companies by providing a CIK in the URL.

## How to Run

1.  **Save the file**: Save the `index.html` file to your local machine.
2.  **Open in Browser**: Open the `index.html` file using any modern web browser.

## Usage

### Default Company (Church & Dwight Co., Inc.)

By default, the application will fetch and display data for Church & Dwight Co., Inc. (CIK: `0000313927`). Simply open `index.html`.

### Viewing Data for Other Companies

You can view data for any other publicly traded company by appending its Central Index Key (CIK) to the URL as a query parameter. For example, to view data for another company (e.g., Apple Inc., CIK: `0000320193`):

Open your browser and navigate to:
`file:///path/to/your/index.html?CIK=0000320193`

The page will automatically update with the new company's information without requiring a full page reload.

## Important Notes on SEC API and User-Agent

The SEC strongly recommends setting a descriptive `User-Agent` header for all API requests. Due to browser security restrictions, client-side JavaScript (as used in this `index.html` file) cannot directly set or control the `User-Agent` header for `fetch` requests. The browser will use its own default `User-Agent`.

**For production environments or strict compliance, it is highly recommended to:**

1.  **Use a Server-Side Proxy**: Implement a small server-side component (e.g., using Node.js, Python, or a service like AIPipe as suggested) that acts as an intermediary. This server would make the requests to the SEC API, set the appropriate `User-Agent` header, and then forward the data to your client-side application.
2.  **CORS**: While direct `fetch` to `data.sec.gov` may work in some browsers or local setups, you might encounter Cross-Origin Resource Sharing (CORS) issues when deploying to a different domain. The provided `index.html` uses a public CORS proxy (`api.allorigins.win`) for non-default CIKs to demonstrate functionality, but this is generally not suitable for production and is subject to the proxy's reliability and rate limits.

## Attachments

-   `uid.txt`: An attached text file referenced within the HTML for demonstration purposes. This file is not processed by the application logic but is made available.
