![Dashboard](dashboard.png)
# Overview
The dashboard page provides a quick and concise view of the performance and status of various data tests. It ensures that any issues in the data are immediately flagged and brought to attention.

---

# Key Components

## Summary Section
  - **Total:** Total number of tests that are being run.
  - **Successes:** Number of tests that have passed without any issues.
  - **Failures:** Number of tests that have failed.
  - **Skips:** Number of tests that were skipped and not executed.
  - **Critical:** Number of tests that are critical.
  - **Warnings:** Number of tests that are warnings.
  - **Info:** Number of tests that are informational.

---

## Patrol Group and Patrol Section
This is represented by the "Hackernews Items are Valid" card in the picture above.
  - **Checkmark and Cross Icons:** These icons provide a quick glance at the group's tests' statuses. The checkmark indicates how many tests passed. The cross indicates how many tests failed. Hover over them to get the exact name of these tests.
  - **Last Run:** Displays the date and time when the latest test was executed.
  - **URLs work:** Represents the name of one of the patrols. The "CRITICAL" label indicates that this is a critical test.
  - **Assign to:** Dropdown menu to assign the test or alert to a specific team member or department.
  - **Parameters:** Button that allow users to update the parameters of the test.
  - **Alerting On:** Toggle to turn on/off the alerting for this test.
  - **Silence Until:** Button to silence the alerts until a specified date.
  - **Delete:** Option to delete the patrol group.
  - **History:** Row of bars (green means success, red means failure, and gray means skipped) that represent the history of the patrol. Hover over the bars to get the exact time of the test and return value. Click on the bars to view the test results.
  - **Open in New Tab Icon:** Opens the latest patrol run in a new tab.

---

# Features

- **Alerting Settings:** A button located at the top right of the dashboard where user names and emails can be defined. These names and emails will be used to assign alerts to specific users.

- **Show All:** Expands all the patrol groups to show all the tests.

---

# Usage

1. Monitor the dashboard regularly to check the status of your data tests.
2. Use the "Assign to" dropdown to delegate responsibility for any test or alert.
3. Adjust test parameters as needed to ensure accuracy.
4. Toggle "Alerting On" to manage alerts for specific tests.
5. Use the "Silence Until" feature to mute alerts temporarily.