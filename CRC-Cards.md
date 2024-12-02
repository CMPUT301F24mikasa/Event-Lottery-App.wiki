### **Main Activity**
| **Responsibilities**                                 | **Collaborators**                     |
|--------------------------------------------------|---------------------------------------|
| - Manages the main UI Home Screen and the navigation bar at the bottom | - UserProfile                        |
| - Handles Admin Verification through deviceID    | - Events                             |
|                                                  | - Admin                              |
|                                                  | - Organizer                          |
|                                                  |  - Notifications                       |


---

### **Notification**
| **Responsibilities**                                                                                      | **Collaborators**                                                                                      |
|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Organizers send notifications to entrants regarding event updates, lottery results, and cancellations. | - UserProfile                                                                                               |
|  - Users can choose to accept or decline notifications                                                                                                         | - Events                                                                                            |
|  - Users can enable/disable notifications                                                                                                        | - Settings                                                                                          |

---

### **Settings**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage user-specific and event-specific settings, including notifications and device-based login preferences. | - User                                                                                                 | 
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

### **Admin**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Browse and remove profiles, events, images, and facilities if they violate the app policy.           | - User                                                                                                 | 
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Images                                                                                               |
|                                                                                                        | - Facilities                                                                                           |
|                                                                                                        | - Notification                                                                                         |
|                                                                                                        | - Profile                                                                                              |

---

### **User Shuffler**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Randomly select participants from an event's waiting list based on available slots.                  | - User                                                                                                 |
| - Handle replacement selections when participants decline or cancel.                                   | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

### **Events**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Organizers manage and update event details.                                                          | - User Shuffler                                                                                        |
| - Handle the waiting list and facilitate the lottery selection process for participants.               | - Notification                                                                                         |
|                                                                                                        | - Settings                                                                                             |
|                                                                                                        | - Admin                                                                                                |

---

### **Entrant**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage user profiles, including personal information and preferences.                                | - Settings                                                                                             |
| - Handle registration for events.                                                                      | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

### **QR Code**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Users can scan to view event details and join the waiting list.                                      | - User                                                                                                 |
| - Hash data from the code will be stored in the organizers' database.                                  | - Events                                                                                               |
|                                                                                                        | - Organizer                                                                                            |

---

### **Organizer**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage events, including creating and updating event details.                                        | - User                                                                                                 |
| - Oversee participant selection and communication.                                                     | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |
|                                                                                                        | - QR Code                                                                                              |

---
