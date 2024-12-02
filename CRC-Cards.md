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
| - Manage user-specific and event-specific settings, including notifications. | - UserProfile                                                                                                 | 
|                                                                                                        | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

### **Organizer**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage events, including creating and updating event details.                                        | - UserProfile                                                                                                 |
| - Oversee participant selection and communication.                                                     | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |
|                                                                                                        | - QR Code                                                                                              |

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

### **UserProfile**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Manage self profiles, including personal information such as name, email, and phone number. As well as profile images                                | - Settings                                                                                             |
| - Handle registration for events.                                                                      | - Events                                                                                               |
|                                                                                                        | - Notification                                                                                         |

---

### **QR Code**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Hash data from the code will be stored.                                      | - QRCodeScanner                                                                                                |
|                                   | - Events                                                                                               |
|                                                                                                        | - Organizer                                                                                            |

---

### **QRCodeScanner**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Scans QR codes to view sign up screen                                                             | - User                                                                                                 |
| - Validates the scanned QR code data before processing.                                                | - Events                                                                                               |
|                                                                                                        | - QR Code                                                                                              |
                                                                                                                                                                                             

---

### **QRCodeDisplay**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Generates QR codes for events, including details like event name and ID.                    | - Events                                                                                               |
| - Allows organizers to share QR codes for users to sign up                            | - Organizer                                                                                            |
|                                                                                                        | - QRCodeScanner                                                                                              |

---

### **Images**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Hold Image data for profile images, event posters, and facility images                   | - UserProfile                                                                                              |
|                        | - Events                                                                                         |
|                                                                                                        | - Facility                                                                                              |

---


### **Facility**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Hold data for Facility created by User                  | - UserProfile                                                                                              |
|                        | - Images                                                                                         |
|                                                                                                        | - Admin                                                                                              |

---

### **Maps**
| **Responsibilities**                                                                                   | **Collaborators**                                                                                      |
|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| - Display location of users                  | - UserProfile                                                                                              | 
|  - Users can enable or disable it                      | - Event                                                                                      |
|                                                                                                        | - Organizer                                                                                              |

---

