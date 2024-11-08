## Notification
| **Responsibilities**                                                                                  | **Collaborators**                                                                                      |
|-------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Organizers send notifications to entrants regarding event updates, lottery results, and cancellations. | - User                                                                                                 |
|                                                                                                       | - Events                                                                                               |
|                                                                                                       | - Settings                                                                                             |

---

## Settings
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage user-specific and event-specific settings, including notifications and device-based login preferences. | - User                                                                                                 |
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

## AdminActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage all events, profiles, images, and ensure the app follows its rules.                            | - User                                                                                                 |
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

## UserShuffler
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Randomly select participants from an event's waiting list based on available slots.                  | - User                                                                                                 |
| - Handle replacement selections when participants decline or cancel.                                   | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

## ManageEvents
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Admins manage and update event details.                                                              | - User Shuffler                                                                                        |
| - Handle the waiting list and facilitate the lottery selection process for participants.               | - Notification                                                                                         |
|                                                                                                        | - Settings                                                                                             |
|                                                                                                        | - Admin                                                                                                |

---

## User
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage user profiles, including personal information and preferences.                                | - Settings                                                                                             |
| - Handle registration for events.                                                                      | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

## QR Code
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Users can scan to view event details and join the waiting list.                                      | - User                                                                                                 |
| - Hash data from the code will be stored in the organizers' database.                                  | - Events                                                                                               |
|                                                                                                        | - Organizer                                                                                            |

---

## Organizer
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage events, including creating and updating event details.                                        | - User                                                                                                 |
| - Oversee participant selection and communication.                                                     | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |
|                                                                                                        | - QR Code                                                                                              |

---

## Attendee
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage attendee-specific information.                                                                | - User                                                                                                 |
| - Track registration and participation in events.                                                      | - Events                                                                                               |

## EventLotterySystem
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage the event lottery system, including drawing winners from the waiting list.                    | - User Shuffler                                                                                        |
| - Handle lottery rules and event management.                                                            | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

## ManageProfilesActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Admins can browse, view, and remove user profiles.                                                    | - User                                                                                                 |
|                                                                                                        | - Settings                                                                                             |
|                                                                                                        | - Events                                                                                               |

---

## EventDetailsActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Displays details of a specific event.                                                                  | - Events                                                                                               |
| - Allows users to join events via a waiting list.                                                      | - QR Code                                                                                              |
|                                                                                                        | - User                                                                                                 |

---

## EventSelectionActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Allow users to select and register for events.                                                      | - Events                                                                                               |
| - Handle user registration based on available slots.                                                    | - User                                                                                                 |

---

## EventManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Handle the core event management tasks, including creating, updating, and removing events.            | - Admin                                                                                                 |
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

## EventRegistration
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage event registration, ensuring proper sign-up processes for participants.                        | - User                                                                                                 |
|                                                                                                        | - Events                                                                                               |

---

## UserProfile
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Store and manage user profile data, including personal and event-related information.                 | - User                                                                                                 |
|                                                                                                        | - Settings                                                                                             |
|                                                                                                        | - Events                                                                                               |

---

## Participant
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Represents an individual participant in the event system.                                             | - User                                                                                                 |
| - Tracks participation status in events and lottery.                                                   | - Events                                                                                               |

---

## EventListAdapter
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Adapter class that binds event data to the UI elements.                                               | - Events                                                                                               |
|                                                                                                        | - EventSelectionActivity                                                                                |

## LotteryManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage the lottery drawing process, selecting winners and participants based on event rules.          | - User Shuffler                                                                                        |
|                                                                                                        | - Events                                                                                               |

---

## WaitingListManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manages the waiting list for events, ensuring participants are added and removed as necessary.         | - Events                                                                                               |
| - Handles updating the waiting list after each lottery or participant removal.                          | - User Shuffler                                                                                        |

---

## UserProfileArrayAdapter
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Adapter class to bind the list of user profiles to a ListView UI element.                             | - UserProfile                                                                                          |
|                                                                                                        | - WaitingListActivity                                                                                  |

---

## UserProfileManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage user profiles, including creating, editing, and deleting user data.                            | - User                                                                                                 |
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Settings                                                                                             |

---

## EventSearchActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Display and allow searching for specific events in the system.                                        | - Events                                                                                               |
| - Handles filtering events based on search criteria.                                                   | - EventDetailsActivity                                                                                 |

---

## EventNotificationManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage notifications related to events (updates, cancellations, reminders).                           | - Notification                                                                                         |
|                                                                                                        | - User                                                                                                 |
|                                                                                                        | - Events                                                                                               |

---

## EventRegistrationManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Handle user registration for events, adding users to the event's waiting list.                        | - Events                                                                                               |
|                                                                                                        | - User                                                                                                 |

---

## EventDetailAdapter
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Adapter for displaying event details in a ListView or similar UI element.                             | - Events                                                                                               |
|                                                                                                        | - EventDetailsActivity                                                                                 |

---

## AdminActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Admin-specific activity for managing users, facilities and events.                                               | - UserProfileManager                                                                                   |
|                                                                                                        | - ManageProfileActivity                                                                                        |                                                                                                        | - ManageFacilitiesActivity

---

## UserManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Handles overall management of users, including creation and deletion.                                 | - User                                                                                                 |
|                                                                                                        | - Settings                                                                                             |

---

## UserManagerActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - UI activity for managing user-specific tasks.                                                        | - UserManager                                                                                          |
|                                                                                                        | - UserProfileManager                                                                                   |

---

## LotteryManagerActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Activity responsible for handling the lottery selection interface.                                    | - LotteryManager                                                                                        |
|                                                                                                        | - Events                                                                                               |

---

## EventParticipantActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - UI activity for participants to interact with event participation.                                    | - User                                                                                                 |
|                                                                                                        | - Events                                                                                               |

---

## EventResultsActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Show the results of an event's lottery draw or selection process.                                     | - Events                                                                                               |
|                                                                                                        | - LotteryManager                                                                                        |

---

## ProfileManager
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage user profile details, including editing and deleting profiles.                                 | - User                                                                                                 |
|                                                                                                        | - Settings                                                                                             |

---

## EventWaitingListActivity
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Display and manage the waiting list for a specific event.                                             | - Events                                                                                               |
|                                                                                                        | - User Shuffler                                                                                        |

