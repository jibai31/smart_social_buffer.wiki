## Get Labels right

**Priorities**

Define right priorities with color code:
- Blocking
- Critical
- High priority
- Low priority

**Components/modules**

Define one label per module, without color.

## Use milestones to group issues and track progress
- Create a "bugs" milestone without a deadline to monitor how many bugs are opened
- Create one milestone per release, and track your release progress

## Assign issues for actions
1. Create the issue without any assignee
1. The Dev assigns to himself issues he's working on
1. The Dev assigns the issues to the QA for review (code review, validation in staging, etc), with maybe a special label "Under review"
1. The QA assigns the issue back to the Dev with either rework request or validation
1. If all OK, the branch is merged to master and deployed --> DONE