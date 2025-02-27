# Dependency
Replace `version` with the most recent [release](https://github.com/No-Not-Jaden/NotBounties/releases)

![Release](https://jitpack.io/v/No-Not-Jaden/NotBounties.svg)
## Maven
```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.No-Not-Jaden</groupId>
    <artifactId>NotBounties</artifactId>
    <version>VERSION</version>
    <scope>provided</scope>
</dependency>
```
## Gradle 
```gradle
dependencyResolutionManagement {
	repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
	repositories {
		mavenCentral()
		maven { url 'https://jitpack.io' }
	}
}

dependencies {
        implementation 'com.github.No-Not-Jaden:NotBounties:VERSION'
}
```
# Usage
This is a very brief overview. If you have any questions, reach out to the developer on [Discord](https://discord.gg/zEsUzwYEx7).
An example plugin with the following items can be found [here](https://github.com/No-Not-Jaden/NotBountiesAPITest)
## Events
Here are the events that can be used along with their methods
### [BountySetEvent](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/bountyEvents/BountySetEvent.java)
- `event.getBounty()` returns the new bounty to be set
### [BountyClaimEvent](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/bountyEvents/BountyClaimEvent.java)
- `event.getBounty()` returns the bounty claimed
- `event.getKiller()` returns the claimer of the bounty
### [BountyEditEvent](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/bountyEvents/BountyEditEvent.java)
- `event.getBeforeEdit()` returns the bounty before the edit
- `event.getAfterEdit()` returns the bounty after the edit
- `event.getEditor()` returns the CommandSender who is editing the bounty
### [BountyRemoveEvent](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/bountyEvents/BountyRemoveEvent.java)
- `event.getBounty()` returns the bounty that is being removed
- `event.getRemover()` returns the CommandSender who is removing the bounty
- `event.isBought()` returns true if the removal was bought
```java
// example of using the BountyClaimEvent to stop a bounty from being claimed
@EventHandler
public void onBountyClaim(BountyClaimEvent event) {
    if (event.getBounty().getName().equals("Not_Jaden")) {
        Bukkit.broadcastMessage("Bounties cannot be claimed on Not_Jaden");
        event.setCancelled(true);
        return;
    }
    Bukkit.broadcastMessage(event.getKiller().getName() + " Claimed the bounty on " + event.getBounty().getName());
}
```
## Getting or Setting Bounties
Use the [BountyManager](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/api/BountyManager.java) class to get current bounties or add new ones.
```java
OfflinePlayer player =  ...;

// get a current bounty
if (BountyManager.hasBounty(player)) {
    Bounty bounty = BountyManager.getBounty(player);
}

// add a new bounty
Player setter = ...;
double amount = 1234.56;
// the Whitelist object accepts an ArrayList of UUIDs and a boolean for blacklist mode;
// this example is for a bounty with restrictions on claiming
Whitelist whitelist = new Whitelist(new ArrayList<>(), false);
BountyManager.addBounty(setter, player, amount, whitelist);
// to set a bounty by the console
BountyManager.addBounty(player, amount, whitelist);
```
## Getting Information from the Bounty Object
There are many functions in the [Bounty](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/Bounty.java) class.  Here are some examples of popular uses of the Bounty object.
```java
// get the bounty
Bounty bounty = BountyManager.getBounty(player); 
// the bounty will be null if there is no bounty for the player
if (bounty == null)
  return;

// the name of who the bounty was set on
String target = bounty.getName();
// the UUID of the target
UUID uuid = bounty.getUUID;
// the total bounty regardless of whitelist
double globalBountyValue = bounty.getTotalBounty();
// the total bounty that anotherPlayer can claim
double claimableBountyValue = bounty.getTotalBounty(anotherPlayer);
```
## Formatting Numbers
To format numbers with NotBounties's number formatter, use the [NumberFormatting](https://github.com/No-Not-Jaden/NotBounties/blob/master/src/main/java/me/jadenp/notbounties/utils/NumberFormatting.java) class.
```java
// formatting a number -> 8.69B with the default config
String formattedNumber = NumberFormatting.formatNumber(8694059678);
// adding the currency prefix and suffix around a formatted number
String totalBounty = NumberFormatting.currencyPrefix + NumberFormatting.formatNumber(bounty.getTotalBounty()) + NumberFormatting.currencySuffix;
```