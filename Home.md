# Smshosting Verify OTP
You can use Smshosting Verify to:
* check that a person has access to a specific phone number
* verify a transaction 
* 2-factor authentication

How to verify a phone number:
1. SmshostingVerify sends a pin via sms to the required number
2. The user inserts pin into application
3. SmshostingVerify check that the PIN entered by user is the one you sent

## Installation
### CocoaPods
Available soon
### Copy File
Copy **SmshostingVerify.swift** file into your project

## Usage
### Initialization
`SmshostingVerify.startWithKeyAndSecret( key:"YOUR_SMSH_KEY", secret:"YOUR_SMSH_SECRET" )`