# Dependency
Replace `version` with the most recent release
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
This is a very brief overview. If you have any questions, reach out to the developer on [Discord](https://discord.gg/zEsUzwYEx7)
## Events
- BountySetEvent
- BountyClaimEvent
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
## Bounties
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