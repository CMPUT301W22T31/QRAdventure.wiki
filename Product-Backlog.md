# LEGEND
### Risk Level
Indicates how impactful implementing a story will be.

Low = Self contained. Impacting only one activity or class.

Medium = Changes will need to be addressed in adjacent classes and activities.

High = Cascading effects through several classes and activities.

### Story Points:
Estimation of size of each task.

Low = Can be implemented within a couple of hours.

Medium = Can be implemented with a day's work.

High = Will take more than a full day to implement.



## [Player]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.01.01 |
| Description | As a player, I want to add new QR codes to my account. |
| Rationale | Players should not only be able to scan QR codes, but the codes should be added to their account |
| Risk Level | Medium |
| Story Points | Medium |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.02.01 |
| Description | As a player, I want to see what QR codes I have added to my account. |
| Rationale | Players should be able to easily access the codes they have added. Make this easily accessible on their profile. |
| Risk Level | Medium |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.03.01 |
| Description | As a player, I want to remove QR codes from my account. |
| Rationale | Players can already collect QR codes, so they should be able to discard them as well. Allow players to easily remove QR codes from their account. It should be easy: accessible in the same area they view their owned QR codes. |
| Risk Level | Medium |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.04.01 |
| Description | As a player, I want to see my highest and lowest scoring QR codes. |
| Rationale | Player stats are important. It should be easy for players to view their highest and lowest scoring QR codes. This could be displayed on their profile, account, or leaderboard pages. So long as it is quick to access and properly emphasized. |
| Risk Level | Low |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.05.01 |
| Description | As a player, I want to see the sum of scores of QR codes that I have scanned. |
| Rationale | Player stats are important. It should be easy for players to see their cumulative score from QR codes they have scanned. This could be displayed on their profile, account, or leaderboard pages. So long as it is quick to access and properly emphasized. |
| Risk Level | Low |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.06.01 |
| Description | As a player, I want to see the total number of QR codes that I have scanned. |
| Rationale | Player stats are important. It should be easy for players to see the total number of QR codes they have scanned. This could be displayed on their profile, account, or leaderboard pages. So long as it is quick to access and properly emphasized. |
| Risk Level | Low |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 01.07.01 |
| Description | As a player, I want to see other player’s profiles |
| Rationale | The social and competitive aspects of the game are important. Players should be able to see other players profiles. These profiles should be visually pleasing and easy to access. |
| Risk Level | High |
| Story Points | Medium |

## [Game QR Codes]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 02.01.01 |
| Description | As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object.|
| Rationale | When players scan a QR code, it should create a record with optional details such as a photo or geolocation. It would be valuable if players could attach a picture related to the QR code in their record, or a geolocation of where they scanned it. These records can serve many purposes! |
| Risk Level | High |
| Story Points | High |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 02.02.01 |
| Description | As a player, I want to be able to comment on QR codes. |
| Rationale | QR codes should have a comment section so that players can easily discuss and read about any QR code. This enhances the social aspect of the app. Comments should be short and easy to read/write. |
| Risk Level | Medium |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 02.03.01 |
| Description | As a player, I want to be able to browse QR codes that I own. |
| Rationale | It is important for players to access their collection of QR codes. Players should be able to browse all the codes they own, and easily see details such as geolocation and attached photos of their scan record. |
| Risk Level | Medium |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 02.04.01 |
| Description | As a player, I want to be able to browse QR codes that other players have scanned. |
| Rationale | It should be simple to see the activity of other plays by browsing codes others have scanned. This system could be extended to sort codes that other players have scanned by distance, popularity, score, or other metrics. |
| Risk Level | Medium |
| Story Points | Medium |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 02.05.01 |
| Description | As a player, I want to see that other players have scanned the same QR code. |
| Rationale | When viewing a QR code, after scanning or from a page, it should display information about other players that have scanned the code. This could include the number of players that have scanned it, and a list of such players. |
| Risk Level | Medium |
| Story Points | Low |

## [Player QR Codes]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 03.01.01 |
| Description | As a player, I want to be able to generate QR codes so that other players can scan my QR code to see my game status. |
| Rationale | All players should have a "StatusQR" that other players can scan. This "StatusQR" would allow players to exchange information without having to search for each other by username. After scanning the code, it could display some information or include a link to their profile. |
| Risk Level | Medium |
| Story Points | High |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 03.02.01 |
| Description | As a player, I want to be able to generate a QR code so that I can log in to another device with the same account. |
| Rationale | Since the app does not have formal account registration, players will need a way to log into their account on other devices. As such, all accounts come with a "LoginQR". When this is scanned by a device, that device is automatically logged into the account associated with that QR. Simple account transferrence! |
| Risk Level | Medium |
| Story Points | High |

## [Player Profile]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 04.01.01 |
| Description | As a player, I want a profile with a unique username and my contact information.  |
| Rationale | Account usernames should be unique so that accounts are more personal and identifiable. Moreover, all accounts should have a profile page which displays their username and contact information. This all serves to enhances the social aspect of the game. |
| Risk Level | Medium |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 04.02.01 |
| Description | As a player, I do not want to log into my application using a username and password as my device can identify me. |
| Rationale | Usernames, passwords, and formal registration is a major turnoff. As such, players should never be asked to login. Their account should be remembered by their device. Moreover, their account login should be transferable to other devices. |
| Risk Level | Medium |
| Story Points | High |

## [Searching]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 05.01.01 |
| Description | As a player, I want to search for other players by username. |
| Rationale | Players should easily be able to search for other plays via username. Since usernames are unique, this feature should be simple and quick. |
| Risk Level | Medium |
| Story Points | Medium |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 05.02.01 |
| Description | As a player, I want to search for nearby QR codes by using geolocation. |
| Rationale | Hunting for QR codes is a vital part of the app, and as such, there should be a page dedicated to showing players QR codes near their geolocation. These QR codes are manifested when other players scan them and record the geolocation. |
| Risk Level | High |
| Story Points | High |

## [Location]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 06.01.01 |
| Description | As a player, I want to see a map of geo-locations of nearby QR codes. |
| Rationale | While a list of nearby codes is useful, a map showing nearby QR codes is better. This map should be up-to-date and visually show nearby QR codes and their approximate location. |
| Risk Level | High |
| Story Points | High |

## [Scoring]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 07.01.01 |
| Description | As a player, I want to see game-wide high scores of all players. |
| Rationale | A leaderboard enhances the social and competitive aspects of the app. As such, anyone should be able to access the leaderboard. The leaderboard should have a category for game-wide high scores of all players. |
| Risk Level | Medium |
| Story Points | Medium |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 07.02.01 |
| Description | As a player, I want an estimate of my ranking for the highest scoring unique QR code. |
| Rationale | A leaderboard enhances the social and competitive aspects of the app. As such, anyone should be able to access the leaderboard. The leaderboard should show the current player's ranking on whatever category they are filtering for. In particular, there should be a category for highest scoring unique QR, and it should show the current players rank in addition to the global best. |
| Risk Level | Low |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 07.03.01 |
| Description | As a player, I want an estimate of my ranking for the total number of QR codes scanned. |
| Rationale | A leaderboard enhances the social and competitive aspects of the app. As such, anyone should be able to access the leaderboard. The leaderboard should show the current player's ranking on whatever category they are filtering for. In particular, there should be a category for total number of QR codes scanned, and it should show the current players rank in addition to the global highest. |
| Risk Level | Low |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 07.04.01 |
| Description | As a player, I want an estimate of my ranking for a total sum of scores of QR codes scanned. |
| Rationale | A leaderboard enhances the social and competitive aspects of the app. As such, anyone should be able to access the leaderboard. The leaderboard should show the current player's ranking on whatever category they are filtering for. In particular, there should be a category for cumulative score, and it should show the current players rank in addition to the global highest. |
| Risk Level | Low |
| Story Points | Low |


## [Privacy]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 08.01.01 |
| Description | As a player, I don’t want the actual code recorded. E.g., so I can scan and score my vaccine passport. |
| Rationale | The app should allow any QR or barcode to be scanned for score. Some codes are too sensitive to be stored raw. As such, the app should never save the code, instead opting to save the irreversible hash of the code instead. |
| Risk Level | Low |
| Story Points | Low |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 08.02.01 |
| Description | I want to be able to decline recording geolocation for privacy reasons. |
| Rationale | The app should allow any QR or barcode to be scanned for score. Some codes may be too sensitive or mobile to have their geolocation saved. As such, players should have the option whether or not they want to record the geolocation when they scan a code. |
| Risk Level | Low |
| Story Points | Low |

## [Owner]()

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 09.01.01 |
| Description | As an owner, I don’t want to store big images online. |
| Rationale | Cloud storage is not limitless nor free. As such, the owner of the app does not wish for recorded player photos to be too large when stored to the cloud. For now, this may be as simple as compressing the photos to a more reasonable size, such as 64kb (subject to change). |
| Risk Level | Low |
| Story Points | Medium |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 09.02.01 |
| Description | As an owner, I want to be able to delete QR codes that are bad or malicious. |
| Rationale | The owner should have ultimate agency over the app he owns. As such, they should be able to delete QR codes they deem problematic. This functionality should be accessible in the app to the owner's account. |
| Risk Level | High |
| Story Points | Medium |

| Type  | Information |
| ------------- | ------------- |
| User Story ID | 09.03.01 |
| Description | As an owner, I want to be able to delete players. |
| Rationale | The owner should have ultimate agency over the app he owns. As such, they should be able to delete players. This would delete the player account and all information associated with that player. This functionality should be accessible in the app to the owner's account. |
| Risk Level | High |
| Story Points | Medium |