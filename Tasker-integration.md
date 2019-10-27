Viscerion includes an optional integration for Tasker and such apps to allow controlling tunnels. This is NOT a recommended feature on rooted devices since malicious apps can alter Viscerion settings.

### Setup

Setting up Viscerion for Tasker support is very straightforward and typically takes less than a minute.

- Head into settings, and enable the tasker integration switch: <details><summary>Screenshot</summary><img src="https://i.imgur.com/SYv5Qov.png" /></details>

- After that, tap the 'External intent secret' setting and write a random string that will be shared between Viscerion and Tasker as a trusted key. <details><summary>Screenshot</summary><img src="https://i.imgur.com/nQe9LWu.png" /></details>

- That's it! The remaining configuration is now on Tasker's end, which I'll let you handle. Here's some important information you'll need.

```
Action: me.msfjarvis.viscerion.SET_TUNNEL_UP (or SET_TUNNEL_DOWN)
Extra: tunnel_name:<name of your tunnel>
Extra: integration_secret:<Secret set in Viscerion>
Package: me.msfjarvis.viscerion
Class: com.wireguard.android.services.TaskerIntegrationReceiver
```