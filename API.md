
All methods can accessed via the Playermanagement object instance:
 Playermanagement.getInstance()

The return value of all methods is boolean.

### Methods:

<br/>
For saving:<br/>
<pre>
savePlayerSync(Player p) 
savePlayerIgnoreDisableSync(Player p) 
savePlayerAsync(Player p)
savePlayerIgnoreDisableAsync(Player p)
disablePlayerSave(Player p)
enablePlayerSave(Player p)
</pre>

<br/>
For loading:<br/>
<pre>
loadPlayerSync(Player p)
loadPlayerIgnoreDisableSync(Player p)
loadPlayerAsync(Player p)
loadPlayerIgnoreDisableAsync(Player p)
disablePlayerLoad(Player p)
enablePlayerLoad(Player p)
</pre>