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

## Available Alerts
 <table>
  <tr>
    <th>Alert Name</th>
    <th>Trigger</th>
    <th>Available Scopes</th>
  </tr>
  <tr>
    <td colspan="3" style="text-align: center;"><b>Servers</b></th>
  </tr>
  <tr>
    <td><code>register_all</code></td>
    <td>When the proxy sends a request for all servers to register themselves.</td>
    <td><code>proxy</code></td>
  </tr>
  <tr>
    <td><code>server_register</code></td>
    <td>When a server successfully registers to a family in the proxy.</td>
    <td><code>proxy</code> <code>family</code></td>
  </tr>
  <tr>
    <td><code>server_unregister</code></td>
    <td>When a server successfully unregisters from the proxy.</td>
    <td><code>proxy</code> <code>family</code></td>
  </tr>
  <tr>
    <td colspan="3" style="text-align: center;"><b>Players</b></th>
  </tr>
  <tr>
    <td><code>player_join_network</code></td>
    <td>When a player successfully joins a server when they connect to the network.</td>
    <td><code>proxy</code> <code>family</code></td>
  </tr>
  <tr>
    <td><code>player_leave_network</code></td>
    <td>When a player leaves the network.</td>
    <td><code>proxy</code> <code>family</code></td>
  </tr>
  <tr>
    <td><code>player_join</code></td>
    <td>When a player successfully joins a server.</td>
    <td><code>proxy</code> <code>family</code></td>
  </tr>
  <tr>
    <td><code>player_leave</code></td>
    <td>When a player leaves a server.</td>
    <td><code>proxy</code> <code>family</code></td>
  </tr>
  <tr>
    <td><code>player_switch</code></td>
    <td>When a player switches from one server in the network to another. Also includes family information.</td>
    <td><code>proxy</code></td>
  </tr>
</table> 