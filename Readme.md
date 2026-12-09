## Running the tests

1. Run the following commands in a terminal from the project directory:
```
npm install -g appium
```
```
pip install robotframework
```
```
appium driver install uiautomator2
```
```
appium driver install xcuitest
```
2. Navigate to the `apps/api` directory and start the API:
```
npm start dev
```
3. Update the IP address in `base.resource` if necessary.
4. Start the Appium server:
```
npx appium
```
5. Run the tests:
```
/android.sh
```
or
```
/ios.sh
```
6. To view the test report, open the `logs` folder in your file browser and open `report.html`.

**Note:** If you encounter the `SSL: CERTIFICATE_VERIFY_FAILED` error when connecting to MongoDB, try the following commands (for macOS):
```
sudo mkdir -p /etc/ssl/certs
sudo ln -s /usr/local/etc/openssl@1.1/cert.pem /etc/ssl/certs/ca-certificates.crt
export SSL_CERT_FILE=/usr/local/etc/openssl@1.1/cert.pem
```