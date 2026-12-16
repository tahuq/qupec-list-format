# qupec-list-format FAQ

Frequently asked questions about qupec-list-format, the Python helper for list format on locale identifiers, with short direct answers.

**Does qupec-list-format modify my files?**

No. It reads input and prints a report; with a fix flag it writes a new file next to the input.

**Is the output stable between runs?**

Yes. Findings are sorted, so identical input gives identical output, which keeps CI diffs clean.

**Which Python versions are supported?**

Current releases are tested on the versions listed in the usage guide.

**How large can the input be?**

It processes one locale at a time where the format allows, so memory stays roughly flat.

**Why only list format?**

Doing one job keeps the code small enough to read in one sitting and easy to audit.

