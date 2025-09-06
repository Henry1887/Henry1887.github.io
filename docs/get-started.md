---
noneSelected: System model is required.
invalidVersion: This doesn't seem to be a valid system version.
methodUnavailable: This Version seems to be patched.
otherPrefix: (Other)
head: [
    ['script', {src: '/assets/js/selecting.js'}]
]
---

# Get Started

Before starting this guide, we will check the current system version of your headset.

### Section I - System Version Check

1. Connect your headset to your pc
1. On your PC open up a console window and run "adb shell getprop ro.build.version.incremental"

### Section II - Check Vulnerability

To find out if your Headset is vulnerable, select your Quest Model from the two options below and Enter the Incremental Version you got from the last section.

<!--@include: @/_internal/consoleVersionSelect.html -->

---
