# Item
- Display item name, date added, price, photo, and tags
- Hold info about make, model, description, and comments

**Collaborators**: [ItemDatabase](#ItemDatabase), [Filter](#Filter), [Sort](#Sort), [Scanner](#Scanner), [User](#User), [Tag](#Tag), [Camera](#Tag)


# Camera
- Takes a photo from phone
- Grabs existing image in gallery from phone
- Attaches photo to relevant item

**Collaborators**: [Item](#Item), [Scanner](#Scanner)

# Filter
- Holds all possible filter arguments
- Adds filter to existing filters
- Deletes filter from existing filters
- Filters [ItemDatabase](#ItemDatabase) based on existing user arguments

**Collaborators**: [ItemDatabase](#ItemDatabase), [Tag](#Tag)

# Sort
- Holds all possible sorting methods
- Adds sorting method to query
- Deletes sorting method from query
- Sorts based on user sorting arguments

**Collaborators**: [ItemDatabase](#ItemDatabase)

# Tag
- Represents a user-made attribute that can be applied to an item
- Stored in [TagDatabase](#TagDatabase) unique to each profile

**Collaborators**: [Item](#Item), [TagDatabase](#TagDatabase)

# TagDatabase
- Database of all existing tags
- Remove tags from database upon request of user

**Collaborators**: [Item](#Item), [User](#User)

# Scanner
- Use camera to either take or retrieve photo of barcode
- Find barcode from image
- Store barcode in item attributes

**Collaborators**: [User](#User)

# UserDatabase
- Store all possible users in user database

**Collaborators**: [User](#User)

# User
- Store username of user
- Store [ItemDatabase](#ItemDatabase) and [TagDatabase](#TagDatabase) for each unique user
- Retrieve [ItemDatabase](#ItemDatabase) and [TagDatabase](#TagDatabase) depending on current user

**Collaborators**: [ItemDatabase](#ItemDatabase), [Tags](#Tags), [TagDatabase](#TagDatabase)


# Database
- Provides a singleton structure for accessing the TagDatabase within the application.

**Collaborators**: [TagDatabase](#TagDatabase), [UserDatabase](#UserDatabase)

# DatabaseHandler
- Handles activities related to the item database

**Collaborators**: [FirebaseFirestore](#FirebaseFirestore)[CollectionReference](#CollectionReference)

# TagDatabase
- Manages the operations related to Tag storage and retrieval in Firestore.

**Collaborators**: [FirebaseFirestore](#FirebaseFirestore), [CollectionReference](#CollectionReference)

# UserDatabase
- Manages the operations related to User storage and retrieval in Firestore.

**Collaborators**: [User](#User), [FirebaseFirestore](#FirebaseFirestore), [CollectionReference](#CollectionReference)

# ItemHolder
- A RecyclerView ViewHolder that stores all data related to rendering an item in the ItemList

**Collaborators**: [TextView](#TextView), [ChipGroup](#ChipGroup)

# ItemListAdapter
- A RecyclerView adapter linking ItemHolder's data to the ItemList
**Collaborators**: [CollectionReference](#CollectionReference) 

# TagHolder
- ViewHolder for a tag item in a RecyclerView, used in TagsListAdapter. It holds the view for an individual tag and its associated data.

**Collaborators**: [TextView](#TextView)

# TagsListAdapter
- Adapter for providing views that represent items in a data set of tags.

**Collaborators**: [RecyclerView](#RecyclerView)


# ItemHandler
- Handles operations related to items such as adding, deleting, and retrieving items from the database.

**Collaborators**: [DatabaseHandler](#DatabaseHandler)

# User
- Represents a user with a name property.

**Collaborators**: [UserDatabase](#UserDatabase), [TagDatabase](#TagDatabase)