# Location

See where a child's computer is. It's off until a parent turns it on in the **Location** tab, for each computer.

<img src="images/location.png" width="560" alt="The Location tab">

- The computer looks up its position every few minutes while it's awake and online. Only the latest position is kept, and turning location off forgets it.
- The child sees a notice that it's on. A child's account can't turn it off.
- **Show on a map** opens OpenStreetMap in a new tab. Nothing is sent to it until you press that.

## Places

Mark the places your child goes, such as Home or School. When the computer is there, type the name in the **Location** tab and press **Mark this place**. From then on the page says "At Home", or that it isn't at a place you've marked.

- Sundial recognizes a place by the Wi-Fi networks around the computer. Those stay on the computer; the server only gets the name. No lookup service is involved, so it works where positions are only rough.
- Mark a big place more than once, from different rooms, with the same name.
- It needs Wi-Fi to be on (not necessarily connected) and NetworkManager, which most desktops use.
- If you get a new router, remove the place and mark it again.
- Turning location off keeps your places.

## Where the position comes from

Sundial asks the computer's own location service, GeoClue, which most Linux desktops include. With Wi-Fi on, GeoClue usually looks up the Wi-Fi networks around the computer; it sends those to the lookup service your Linux distribution set up, such as [beaconDB](https://beacondb.net). Accuracy depends on the area: often a street or a building, sometimes only a city.

A wide result is marked as a rough area. It's often the internet provider's location, not the computer's, and a VPN can make it wrong.

## If it doesn't work

| Message | What to do |
|---|---|
| Sundial on this computer needs an update | Update Sundial there (0.3.1 or later) |
| No location service | Install `geoclue-2.0` on that computer (`geoclue2` on Fedora and Arch) |
| It hasn't seen any Wi-Fi networks | Turn on Wi-Fi there and try again in a minute |
| Update Sundial to mark places | Update Sundial there (0.3.2 or later) |
| No position found | Turn on Wi-Fi there, even if it uses a cable |

While location is on, Sundial adds `/etc/geoclue/conf.d/90-sundial.conf`, and removes it when it's turned off or Sundial is uninstalled.
