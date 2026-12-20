# Which post led to this visit?

Abdullah Hussain · Digital Forensics · Beginner Task 03 · @nexlevr

[Read the test report](Task-03_UTM-Tracking.pdf) · [View the landing page source](index.html)

## Try it in a browser

Download index.html from GitHub and open the saved file in a browser. No installation or account is required.

1. Select **Diagram post**. The page reads the URL and matches the LinkedIn diagram.
2. Select **Report post**. Only the content changes, from diagram_post to report_post.
3. Select **Instagram story**. The source changes to instagram while the campaign stays forensics_lab.
4. Select **Untagged visit**. The page clears attribution instead of carrying over the previous label.

## Test links

Each relative URL points to the same local page.

```text
index.html?utm_source=linkedin&utm_medium=social&utm_campaign=forensics_lab&utm_content=diagram_post
index.html?utm_source=linkedin&utm_medium=social&utm_campaign=forensics_lab&utm_content=report_post
index.html?utm_source=instagram&utm_medium=social&utm_campaign=forensics_lab&utm_content=story
```

## Results and limitations

Local JavaScript tests using jsdom matched all three tagged links, returned no attribution for an untagged visit and rejected incomplete or conflicting tags. The page uses URLSearchParams and displays the current visit only. It has no analytics backend.

A forwarded link can retain its original campaign label. To measure actual campaign results, use a consent-aware analytics destination and compare visits by campaign and content. No live traffic or campaign performance is claimed here.

[Google Analytics campaign URL guide](https://support.google.com/analytics/answer/10917952?hl=en)
