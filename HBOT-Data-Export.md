## Purpose
To prevent REDCap from crashing while exporting too many records, you can define a REDCap report that only exports a small set of records. Below is the instructions of creating such report for records from the recent # of months.
> NOTE: The following instruction uses the `[date_refer]` field for date comparison.
> To check which field you'd like to use: \
> `[demo_date]` "Date this redcap record was started" \
> `[date_refer]` "Date referral received at your unit"
>
> <img width="600" alt="image" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/7c90f600-1353-476a-a23e-a68ee2b4169c">

## Instructions
### Create new report with selected instruments
In the page **Data Exports, Reports, and Stats**, instead of exporting all data, click `Make custom selections`:

<img width="899" alt="click `Make custom selections`" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/22bcbcc9-edfe-4c34-8f93-e2462e13f885">


_Hold `shift`_ and select the first 4 instruments, then do `Export Data`.\
If it's still too big for REDCap to export, click `+ Create report` and continue the steps below.

<img width="899" alt="_Hold `shift` and select the first 4 instruments" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/45f49441-b602-4c1c-bc30-a7180f2c4589">

### Create a report for recent 12 months of data

<img width="899" alt="Name the report anything" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/5f429960-d5da-4156-a5e8-a93a1d8ecf14">

Give the report a name, then scroll all the way down... until you find `STEP 3`, and click `Use advanced logic`.

<img width="899" alt="click `Use advanced logic`" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/0e24151e-1edb-4477-8656-58ca8f97061d">

It should bring up a text box where you can input the following REDCap logic.
Copy and paste the logic below into the text box.
```
[date_refer]<>'' AND datediff([date_refer], 'today', 'y') < 1
```
> This logic assumes that a referral date has been entered for ALL patients.
> If you want to use "Date this redcap record was started" instead, change _both_ of the `[date_refer]` to `[demo_date]`.

This filters out all the records of a referral date within the recent 1 year, so you should be able to REUSE the same report for future quarterly data exports.
If it's still too big for REDCap to handle you can change `< 1` to `< 0.75` (12 months is 1 year, 0.75 is 9 months, etc.)


### Save the report
After saving the report, do NOT "View report" as it might crash REDCap again.
Instead `Return to my reports and exports`.

<img width="600" alt="Save and 'Return to my reports and exports'" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/f03918ea-ecc0-48db-ad87-db07ef07b82a">

### Export data from a report
Now we are back to the "Data Exports, Reports, and Stats" page. Find the newly saved report at the very bottom and select `Export data`

<img width="899" alt="export data of the new report" src="https://github.com/spacemedicinelab/public-wiki/assets/14019905/714f248a-faf4-46ca-ba42-b418dac1fbb3">
