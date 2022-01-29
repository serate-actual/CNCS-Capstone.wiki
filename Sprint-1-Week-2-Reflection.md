# Accomplishments
* Began connecting with the Leahy Center
  - This week, I had a scheduled appointment with Dylan at the Leahy Center to do a walkthrough of the building and explain several of the methods I would be using for the pen test. We had a bit of discussion about the RoE and scope while we were there and I also pushed the issue with Joe in a follow-up email. I followed up on the email again on Friday. Currently, the ball is in their court to respond but I will keep politely reminding them. 
* Recon'd the Leahy Center
  - During my walkthrough of the Leahy center, I did some recon and found a few different vulnerabilities to exploit including: Unlocked doors, large gaps under the door, large gaps next to crash bars. This allowed me to visualize and begin formulating a plan for the pen test. 
* Ordered pen test tools
  - I ordered an elevator key for the Leahy Center
* Ordered material for the Raspi project
  - I ordered a USB WiFi NIC for the Raspi project
* Set up Kali Linux on the Raspi and set up SSH 
# Issues encountered
* Ordered the wrong material for the Raspi project
  - I had to order a mini-HDMI to HDMI female convertor, but I bought micro-HDMI to HDMI female. This wasted a best buy trip. 
  - I ordered a Bluetooth USB adapter, thinking it was a WiFi NIC.
* Issues with the Raspi project
  - SSH requires two NICs. Ordering NICs is hard for me, as apparently I can't actually do it correctly.
* Switched focus for the Raspi project
  - I initially was looking to use pyrcrack, a python interface for airmon, airdump, etc. I found it would force me to learn asyncio. I believe this is out of scope, as it's a whole new concept. I switched focus to bsside-ng, which is a CLI interface that automatically performs an attack to get the authentication packets for WPA2. 
# Lessons learned
* Read what you are ordering CAREFULLY 
  - This would probably have saved me $30 in material and gas alone. Double check what you are ordering!!!
# Stuff for next week
* I am waiting on a shipment from digikey for the NIC, which will limit how far the Raspi side project goes. I will keep working with the Leahy center, and probably check in again mid-week if I don't receive any communications from them.