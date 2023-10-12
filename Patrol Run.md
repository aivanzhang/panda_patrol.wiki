![Patrol Run](run.png)
# Overview:
The "Patrol Run" page provides in-depth details of a specific test run, showing the success status, the duration of the test, code associated with the test, its return value, exception (if any), and logs.

---

# Key Components:

- **Hackernews Items are Valid**
This header indicates the title of the specific patrol group that was run.
- **URLs work**
This section indicates the status of the patrol run, name of the patrol, as well as the severity assigned to it.
- **Duration**
How long the test took to complete as well as the start and end time.
- **History:** Row of bars (green means success, red means failure, and gray means skipped) that represent the history of the patrol. Hover over the bars to get the exact time of the test and return value. Click on the bars to view the test results.
- **Assign to:** Dropdown menu to assign the test or alert to a specific team member or department.
- **Parameters:** Button that allow users to update the parameters of the test.
- **Alerting On:** Toggle to turn on/off the alerting for this test.
- **Silence Until:** Button to silence the alerts until a specified date.
- **Resolve:** (If test failed) will resolve the test and mark it as a success.
- **Check**
Code snippet related to the specific patrol.
- **Return Value**
Return value that the test returns upon its completion.
- **Exception**
Exception (if any) generated during the test run.
- **Logs**
Logs generated during the test run.

# Usage:

1. View the details of the test to understand its purpose and the checks its performance.
2. Analyze the "Logs" section to get the proper context on the test.
3. Review the "Return Value" to track the test over time.
4. Inspect the code in the "Check" section if any modifications or understanding of the test logic is needed.

---

# Recommendations:

- If any issues arise with the test, refer to the "Logs" and "Exception" sections for a detailed trace.
- Regularly review the code in the "Check" section to ensure it aligns with the evolving nature of the data and the test's requirements.
