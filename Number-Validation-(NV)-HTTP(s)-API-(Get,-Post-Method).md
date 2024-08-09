This page provides a reference for all features available to you via the HTTP interface for number validation queries.

The HTTP-API allows you to integrate your system (client) to the Number Validation service using the HTTP protocol to request network information. HTTPS is also supported for secure transactions using SSL encryption.

The Client issues either a GET or POST request to the NV HTTP API supplying a list of required parameters. Our system issues back an HTTP response in JSON format which indicates the status of the number, including the country, MCC, MNC, and operator information.

This service validates if the phone number is in the correct format, verifies the correct country code, and identifies the original network where the number was registered. Unlike the HLR Lookup, the Number Validation service is offline and does not provide live data.

Our Number Validation tool allows users to perform bulk checking of up to 30 numbers at once by separating them with commas. This feature saves time and enhances efficiency, making it ideal for businesses and individuals who need to verify multiple phone numbers quickly. By integrating our NV API, you can seamlessly incorporate this functionality into your application, ensuring accurate and up-to-date information on number status.

