# Analytics setup playbook

Abdullah Hussain · Digital Forensics · Advanced Task 02 · @nexlevr

[Read the implementation guide](Analytics-Setup-Playbook.pdf) | [Download the QA checklist](Analytics-QA-Checklist.csv)

## Choose the right outcome

| Business | Primary event | Confirmation |
|---|---|---|
| Store | purchase | Order accepted with a unique transaction ID |
| Service provider | generate_lead | Valid enquiry accepted |
| Membership site | sign_up | Account created |

## Use the playbook

1. Choose an outcome, define its denominator and identify a business record for verification.
2. Configure the GA4 property, web stream and Google Tag Manager container. The example uses basic consent mode.
3. Map the relevant events to confirmed actions and test them on a staging site.
4. Copy the CSV before testing. Record Pass, Fail or N/A for each check, with a reason for exclusions. Keep private evidence outside the public repository.
5. Publish a named version after applicable checks pass. Repeat the checks after site or tag changes.

The guide includes an illustrative calculation and a sample campaign URL. The checklist is a reusable template. No live property was configured and no production tests were performed.

[Assignment](https://www.nexlevr.app/resources/digital-forensics/advanced) · [Google Analytics setup](https://support.google.com/analytics/answer/9304153) · [Google Tag Manager preview](https://support.google.com/tagmanager/answer/6107056)
