> ## AWS Best Security Practices

- AWS best practices for inactive IAM users involve proactively identifying and removing unused credentials to minimize security risks. Key actions include disabling access keys and console passwords unused for 45–90 days, auditing using the "Last activity" column in the IAM console, and automating cleanup via AWS Lambda or [IAM Access Analyzer](https://aws.amazon.com/blogs/security/iam-access-analyzer-simplifies-inspection-of-unused-access-in-your-organization/).
______________________________________________________
<html>
<body>
<!--StartFragment--><h2 data-start="2627" data-end="2638">Overview</h2>
<p data-start="2640" data-end="2781">This cmdlet analyzes AWS IAM credential report data to identify users that have not performed any activity within a specified number of days.</p>
<p data-start="2783" data-end="2811">Inactive accounts represent:</p>
<ul data-start="2813" data-end="2880">
<li data-start="2813" data-end="2832">
<p data-start="2815" data-end="2832">credential sprawl</p>
</li>
<li data-start="2833" data-end="2858">
<p data-start="2835" data-end="2858">attack surface increase</p>
</li>
<li data-start="2859" data-end="2880">
<p data-start="2861" data-end="2880">unused access risks</p>
</li>
</ul>
<p data-start="2882" data-end="2932">Regular cleanup improves overall security posture.</p>
<hr data-start="2934" data-end="2937">
<h2 data-start="2939" data-end="2967">Security Checks Explained</h2>
<h3 data-start="2969" data-end="2999">Activity sources evaluated</h3>
<p data-start="3001" data-end="3053">For each IAM user, the following fields are checked:</p>
<ul data-start="3055" data-end="3139">
<li data-start="3055" data-end="3079">
<p data-start="3057" data-end="3079">Console password usage</p>
</li>
<li data-start="3080" data-end="3109">
<p data-start="3082" data-end="3109">Access key 1 last used date</p>
</li>
<li data-start="3110" data-end="3139">
<p data-start="3112" data-end="3139">Access key 2 last used date</p>
</li>
</ul>
<p data-start="3141" data-end="3205">The <strong data-start="3145" data-end="3165">most recent date</strong> among these determines activity status.</p>
<hr data-start="3207" data-end="3210">
<h2 data-start="3212" data-end="3230">Detection Logic</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Condition | Status
-- | --
No activity ever | Inactive
Last activity < threshold | Inactive
Recent activity | Active

</div></div>
<p data-start="3375" data-end="3405">Default threshold: <strong data-start="3394" data-end="3405">90 days</strong></p>
<hr data-start="3407" data-end="3410">
<h2 data-start="3412" data-end="3425">Parameters</h2>
<h3 data-start="3427" data-end="3438"><code data-start="3431" data-end="3438">-Days</code></h3>
<p data-start="3439" data-end="3478">Number of inactivity days<br data-start="3464" data-end="3467">
Default: 90</p>
<h3 data-start="3480" data-end="3499"><code data-start="3484" data-end="3499">-OnlyInactive</code></h3>
<p data-start="3500" data-end="3527">Returns only inactive users</p>
<h3 data-start="3529" data-end="3550"><code data-start="3533" data-end="3550">-IncludeSummary</code></h3>
<p data-start="3551" data-end="3584">Adds total/active/inactive counts</p><!--EndFragment-->
<hr data-start="2934" data-end="2937">

<img width="930" height="535" alt="image" src="https://github.com/user-attachments/assets/3e0fff62-36fe-4a64-8daa-4fb1dcdf6bb1" />


</body>
</html>
____________________________________________________________________________

 Sample Output
------------------------

<img width="953" height="470" alt="image" src="https://github.com/user-attachments/assets/f2c195f0-1651-4b33-8511-0930588c1f8d" />
