Discord webhooks allow you to send alerts directly to Discord channels.
All webhook messages are referred to as "alerts." When a particular event occurs, an alert will be sent to the proper webhooks.

## Alert Privacy
Discord Webhooks will NEVER include private details such as IP Addresses in alerts!
Because of this, you should make sure you are setting human-readable names in your RC-Paper configurations.

## Scope
You can set the scope of a webhook using the scope flag.
Available options are:
 <table>
  <tr>
    <th>Scope</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>proxy</code></td>
    <td>The proxy scope, alerts will be sent no matter what.</td>
  </tr>
  <tr>
    <td><code>family</code></td>
    <td>A family scope (the name of the family to target should be provided using the <code>target-family</code> tag.) Alerts will only trigger if they are related to this specific family.</td>
  </tr>
</table> 

## Alerts
Alerts will only fire if they're used in the correct scope.

### Scope: Proxy
 <table>
  <tr>
    <th>Alert Name</th>
    <th>Trigger</th>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center;"><b>Servers</b></th>
  </tr>
  <tr>
    <td><code>register_all</code></td>
    <td>When the proxy sends a request for all servers to register themselves.</td>
  </tr>
  <tr>
    <td><code>server_register</code></td>
    <td>When a server registers to the proxy.</td>
  </tr>
  <tr>
    <td><code>server_unregister</code></td>
    <td>When a server unregisters from the proxy.</td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center;"><b>Players</b></th>
  </tr>
  <tr>
    <td><code>player_join</code></td>
    <td>When a player successfully connects to the proxy.</td>
  </tr>
  <tr>
    <td><code>player_leave</code></td>
    <td>When a player leaves the proxy.</td>
  </tr>
  <tr>
    <td><code>player_join_family</code></td>
    <td>When a player joins a family.</td>
  </tr>
  <tr>
    <td><code>player_leave_family</code></td>
    <td>When a player leaves a family.</td>
  </tr>
  <tr>
    <td><code>player_switch_server</code></td>
    <td>When a player switches from one server in the proxy to another.</td>
  </tr>
  <tr>
    <td><code>player_switch_family</code></td>
    <td>When a player switches from one family in the proxy to another.</td>
  </tr>
  <tr>
    <td><code>disconnect_catch</code></td>
    <td>When a player disconnects or is kicked from a family and the root family catches them before they're kicked from the proxy.</td>
  </tr>
</table> 

### Scope: Family
 <table>
  <tr>
    <th>Alert Name</th>
    <th>Trigger</th>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center;"><b>Servers</b></th>
  </tr>
  <tr>
    <td><code>register_all</code></td>
    <td>When <code>/rc register family <family name></code> is used.</td>
  </tr>
  <tr>
    <td><code>server_register</code></td>
    <td>When a server successfully registers to the family.</td>
  </tr>
  <tr>
    <td><code>server_unregister</code></td>
    <td>When a server successfully unregisters from the family.</td>
  </tr>
  <tr>
    <td colspan="2" style="text-align: center;"><b>Players</b></th>
  </tr>
  <tr>
    <td><code>player_join</code></td>
    <td>When a player successfully connects to the family.</td>
  </tr>
  <tr>
    <td><code>player_leave</code></td>
    <td>When a player leaves the family.</td>
  </tr>
  <tr>
    <td><code>player_switch</code></td>
    <td>When a player switches from one server in the family to another.</td>
  </tr>
</table> 