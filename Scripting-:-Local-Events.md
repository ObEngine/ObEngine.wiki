❗️ This part of the guide will use a feature we didn't see yet ❗️ 

But don't worry, I'll try by best to explain the concept in a simple way.

Each GameObject Script Component does have 4 default Local Triggers which are the following ones : 

| Trigger | Description | Permanent |
| ------- | ----------- | --------- |
| Init | Called when the GameObject is being created | No |
| Update | Called at every update in the Game Loop | Yes |
| Save | Called when the GameObject is being dumped | No |
| Delete | Called when the GameObject is deleted | No |

> Of course you can use more Local Triggers using GameObject extensions (and we will see that later) or create your own Local Triggers !

Let's check the Triggers Parameters of these 4 Local Triggers we already saw : 

| Trigger | Parameters |
| ------- | ---------- |
| Init | `Dynamic Parameters` |

<dl>
  <p style="color:blue;"><b>Hello</b></p>
</dl>