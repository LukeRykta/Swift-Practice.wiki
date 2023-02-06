# Contacts
![image](https://user-images.githubusercontent.com/80142097/216882739-3b22a682-a089-43bc-8f26-dda7382e42d3.png)

**Introduction**

> The Contacts framework provides Swift and Objective-C APIs to access the user’s contact information. Because most apps read contact information without making any changes, this framework is optimized for thread-safe, read-only usage.

### [Requesting authorization](https://developer.apple.com/documentation/contacts/requesting_authorization_to_access_contacts) to access contacts:
Request permission from the user to read, create, and modify their Contacts entries.

1. **Overview**

> * To check whether your app has authorization, use [authorizationStatus(for:)](https://developer.apple.com/documentation/contacts/cncontactstore/1403143-authorizationstatus).
> * When the authorization status is [CNAuthorizationStatus.notDetermined](https://developer.apple.com/documentation/contacts/cnauthorizationstatus/notdetermined), you can request authorization, which displays a prompt to the user.

2. **Configure your information property list file**

> * Add the required [NSContactsUsageDescription](https://developer.apple.com/documentation/bundleresources/information_property_list/nscontactsusagedescription) key to your app’s Info.plist file.

> _NOTE: The value for this key is a string that describes what your app does with the user’s contacts. Be concise, but clear, so users feel confident granting authorization. Your app terminates if you request authorization without this key in the_ [Info.plist file](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Introduction/Introduction.html).


3. **Request authorization from your app**

> * Call the [requestAccess(for:completionHandler:)](https://developer.apple.com/documentation/contacts/cncontactstore/1402873-requestaccess) class method of [CNContactStore](https://developer.apple.com/documentation/contacts/cncontactstore) before accessing Contacts entries. Specify [CNEntityType.contacts](https://developer.apple.com/documentation/contacts/cnentitytype/contacts) in the call.

> _NOTE: The system remembers your app’s authorization status so that subsequent calls to the_ [requestAccess(for:completionHandler:)](https://developer.apple.com/documentation/contacts/cncontactstore/1402873-requestaccess) _method don’t prompt the user again._