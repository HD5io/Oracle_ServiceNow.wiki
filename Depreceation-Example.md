<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><p>Below is a <strong>real, documented Oracle B2C Service deprecation example</strong>, shown end‑to‑end so you can see <strong>how Oracle announces it, what customers had to do, and what happened if they didn’t act</strong>.</p>
<hr>
<h2>Real example: <strong>Oracle B2C Service Customer Portal 2.0 (CP 2.0) Deprecation</strong></h2>
<h3>What was deprecated?</h3>
<p><strong>Customer Portal version 2.0</strong>, the older customer-facing portal framework in Oracle B2C Service.</p>
<p>Oracle deprecated it in favor of <strong>Customer Portal 3.x / Responsive Customer Portal</strong>, which is more secure and supported.</p>
<hr>
<h2>Timeline (actual Oracle dates)</h2>


























Stage | Date
-- | --
Deprecation announced | November 2012
Deprecation period | 2012 → 2023
End of Life (EOL) | November 2023
Replacement | Customer Portal 3.9+ (responsive, modern widgets)


<p>Oracle officially stated that CP 2.0 would no longer be tested or supported and was highly susceptible to breaking during quarterly updates. <a href="https://cx-sp.custhelp.com/app/answers/detail/a_id/8650/~/oracle-b2c-service-customer-portal-2.0-deprecation-announcement">[cx-sp.custhelp.com]</a></p>
<hr>
<h2>What Oracle told customers</h2>
<p>Oracle clearly warned that:</p>
<ul>
<li>CP 2.0:
<ul>
<li>Would <strong>not be enhanced</strong></li>
<li>Would <strong>not be tested</strong></li>
<li>Could <strong>break during quarterly updates</strong></li>
</ul>
</li>
<li>Customers were <strong>strongly encouraged to migrate</strong></li>
<li>Oracle would <strong>not protect or fix custom CP 2.0 implementations</strong></li>
</ul>
<p>This guidance is documented in Oracle B2C Service Answer ID 8650. <a href="https://cx-sp.custhelp.com/app/answers/detail/a_id/8650/~/oracle-b2c-service-customer-portal-2.0-deprecation-announcement">[cx-sp.custhelp.com]</a></p>
<hr>
<h2>What customers had to do (responsibility)</h2>
<p>Customers needed to:</p>
<ol>
<li>Identify any:
<ul>
<li>CP 2.0 pages</li>
<li>Custom widgets</li>
<li>JavaScript / CSS customizations</li>
</ul>
</li>
<li>Rebuild them using:
<ul>
<li>Customer Portal 3.x widgets</li>
<li>Responsive layout</li>
</ul>
</li>
<li>Test in:
<ul>
<li>Test and staging environments</li>
</ul>
</li>
<li>Go live <strong>before November 2023</strong></li>
</ol>
<p>Oracle did <strong>not</strong> migrate portals automatically.</p>
<hr>
<h2>What happened if customers ignored it</h2>
<h3>During deprecation (before EOL)</h3>
<ul>
<li>Portals kept working</li>
<li>BUT:
<ul>
<li>No fixes</li>
<li>Increased risk each quarterly release</li>
<li>Oracle Support discouraged troubleshooting</li>
</ul>
</li>
</ul>
<h3>After EOL (November 2023)</h3>
<ul>
<li>CP 2.0 became <strong>unsupported</strong></li>
<li>Common outcomes:
<ul>
<li>Customer portal pages failed</li>
<li>Styling and widgets broke</li>
<li>Quarterly upgrades were <strong>blocked</strong></li>
<li>Emergency remediation required</li>
</ul>
</li>
</ul>
<p>Oracle explicitly warned that deprecated features are <strong>very susceptible to breaking during updates</strong>. <a href="https://cx-sp.custhelp.com/app/answers/detail/a_id/8650/~/oracle-b2c-service-customer-portal-2.0-deprecation-announcement">[cx-sp.custhelp.com]</a></p>
<hr>
<h2>Why this is a “textbook” deprecation example</h2>
<p>This case shows exactly what Oracle means when they say:</p>
<blockquote>
<p><em>Customers are responsible for addressing deprecations before removal, or site readiness to update is lost.</em></p>
</blockquote>
<p><strong>Key lessons:</strong></p>
<ul>
<li>Oracle gives years of notice</li>
<li>Oracle does not fix deprecated customizations</li>
<li>Waiting until removal creates upgrade and stability risks</li>
<li>Migration is always easier during the deprecation window</li>
</ul>
<hr>
<h2>Short comparison to another real deprecation</h2>
<h3>Internet Explorer 11 support in Oracle B2C Service</h3>
<ul>
<li>Oracle stopped supporting IE11 starting with release <strong>20D</strong></li>
<li>Customers using IE11:
<ul>
<li>Lost support</li>
<li>Experienced console and UI issues</li>
<li>Had to migrate to Edge/Chrome/Firefox</li>
</ul>
</li>
</ul>
<p>Oracle published this officially in Answer ID 11776. <a href="https://cx-sp.custhelp.com/app/answers/detail/a_id/11776/~/support-ending-for-microsoft-internet-explorer-11-with-microsofts-online">[cx-sp.custhelp.com]</a></p>
<hr>
<h2>Takeaway you can reuse internally</h2>
<blockquote>
<p>Oracle deprecations are long‑term warnings, not optional notices.<br>
If we do not act during the deprecation window, Oracle may remove the capability, block upgrades, or leave us unsupported.</p>
</blockquote>
<hr>

</body>
</html>