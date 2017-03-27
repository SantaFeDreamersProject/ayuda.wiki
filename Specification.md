# Description/User Story

An Agency Member has determined there is a real situation underway and have identified a person or group of people that need legal assistance. The Agency Member navigates to the Callout UI and enters in the required information and submits the form. When form is submitted:

- Client receives notification/reminder of rights (do not speak to ICE at all)
- Client receives notification that request for legal assistance has been made
- Everyone on responder list is sent a notification that there is a situation where a client needs help, and the location of the client, along with a link to the responder form

A responder receives the text, navigates the responder form and completes the form, saying they can respond. Upon submission:

- Everyone on the responder list is notified that someone has responded and they are no longer needed for this situation. 
- All of the clients details (they don't get this until they affirm they can respond) are shown to the responder
- The responder also receive a secret word to give to the client so they know that the person is who they say they are.
- The client is notified that the responder is coming, their name and ETA, and the secret word.
- No one else can complete the responder form, if someone happens to click on the form link from the previous text, the form will indicate that someone has already responded

# Form Requirements

## Callout UI

The Callout UI is an internal form used to initiate a callout. It's presumed this will be available only to an internal team member, and will require authentication.

### What information is required to initiate a callout?

- Phone number of client
- Name of client
- Location of client
- Details of situation
- Any additional information

## Responder/attorney list UI

This is the list of responders that are available to help people in emergency situations.

- Add new responder
- Remove responder
- Edit responder details

### What information is required to add a responder?

- Name
- Phone #
- Bilingual?
- Location/Address

## Attorney Response UI

This is the form the responder/attorney uses to respond to a request for assistance.

### What information is required to respond?

- Name
- Can you show up?
- ETA
