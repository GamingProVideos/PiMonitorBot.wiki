<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Raspberry Pi Discord Bot Commands</h1>
<p>This page documents all slash commands available in the Raspberry Pi Discord bot, including purpose, usage, and options.</p>
<hr>
<h2><code inline="">/temp</code> – TempCommand</h2>
<p><strong>Description:</strong> Shows current Raspberry Pi CPU, GPU temperatures, and fan speed.</p>
<p><strong>Usage:</strong></p>
<pre><code>/temp
</code></pre>
<p><strong>Fields:</strong> CPU Temperature, GPU Temperature, Fan Speed</p>
<hr>
<h2><code inline="">/setinterval</code> – SetIntervalCommand</h2>
<p><strong>Description:</strong> Sets the reporting interval for auto status reports.</p>
<p><strong>Options:</strong></p>

Name | Type | Required | Description
-- | -- | -- | --
minutes | INTEGER | Yes | Interval in minutes


<p><strong>Examples:</strong></p>
<pre><code>/setfan mode:manual speed:70
/setfan mode:auto
</code></pre>
<hr>
<h2><code inline="">/rebootpi</code> – RebootPiCommand</h2>
<p><strong>Description:</strong> Reboots the Raspberry Pi safely via Discord.</p>
<p><strong>Usage:</strong></p>
<pre><code>/rebootpi
</code></pre>
<p><strong>Notes:</strong> Admin role required; confirmation sent before reboot.</p>
<hr>
<h2><code inline="">/overclock</code> – OverclockCommand</h2>
<p><strong>Description:</strong> Shows CPU and GPU overclock information in MHz.</p>
<p><strong>Usage:</strong></p>
<pre><code>/overclock
</code></pre>
<p><strong>Fields:</strong> CPU Frequency, GPU Frequency</p>
<hr>
<p><strong>Notes:</strong></p>
<ul>
<li>
<p>All commands respect the admin role defined in <code inline="">Config</code>.</p>
</li>
<li>
<p>Auto-reporting, fan control, and temperature warnings integrate with <code inline="">/status</code> and <code inline="">/setfan</code>.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>