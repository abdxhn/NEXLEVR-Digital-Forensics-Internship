# How analytics data is collected

**Abdullah Hussain** · Digital Forensics · Beginner Task 01 · @nexlevr

[Read the two-page report and sources](Task-01_Analytics-Data-Collection.pdf)

## Did the student actually download the guide?

A student clicks a PDF link. With GA4 file measurement enabled and analytics consent granted, the site can record a `file_download` event. That event captures the click. The connection might still drop before the PDF arrives.

![A visitor's consent choice determines whether the analytics tag can record the PDF click in basic consent mode](Analytics-Flow.png)

## How to interpret the result

- **Check consent first.** In the basic setup shown here, visitors can decline analytics and still access the PDF.
- **Check what was counted.** One browser can generate several clicks. A cookie identifier cannot establish who used the browser.
- **Compare records carefully.** Align timestamps and file paths before comparing analytics events with server responses. Check for caching and repeated requests.

The event example and counts are illustrative. No live visitor data was collected. The report uses EU cookie guidance as a specific example and links to the original documentation.

[Digital Forensics beginner track](https://www.nexlevr.app/resources/digital-forensics/beginner) · [NEXLEVR](https://www.nexlevr.app/)
