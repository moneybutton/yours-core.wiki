# Technical ideas summary
This is a compilation of ideas from the Slack channel, plus a few additions as I thought of them. Please strike anything that doesn't make sense or fit with the plan. A lot of this is not necessary for MVP.

## Data

- Data should be stored in a content addressable storage network, such as IPFS
- All records for the social overlay would refer to these objects by hash

## Channels/Collectives/Listings (Post Listing)

- A seed key-pair defines the root of the channel
- public key verifies posts are allowed if they have been encrypted with the private key
- One or more authors may have the private key, or it may be public
- Channels are listed on the blockchain for canonical discovery
- Channels have eventual consistency, potentially using a gossip protocol https://en.wikipedia.org/wiki/Gossip_protocol
- A single author channel is like Twitter
- A multi-author channel is like a blog or facebook page
- An open channel is like a forum or subreddit
- The public key may be known to everyone, or be private to a closed group of subscribers
- An author can request deletion of their own post, but it's reliant on the network to honour that request
- Any other user can create a moderation channel which identifies their filter on the content
- End users can subscribe to the channel directly, or to a combination of filters
- A channel content type could determine if it contains text, a photo album, etc. and give a hint for rendering
- A post could be a link to a new single-author channel containing a photo album for example.

## Comments (Tree)

- Anyone may post a comment (potentially depending on the channel rules)
- A comment has a predecessor, which may be the root post in the channel
- Comments are text only? Maybe with a link attached for embedding a facebook-style oembed card.
- Again, anyone can create moderation views of the comments which can be subscribed to
- Comments also have eventual consistency using a gossip protocol

## Messages

- A message inbox can be thought of as a reverse channel
- Messages are encrypted with the public key rather than the private key
- Once a message is sent, it establishes a new private channel in which the public and private keys are known only to the participants
- The new channel is used for reply threads
- Attachments can be private channels too, as with public channels
- Caveat: since there is likely only one subscriber to a mailbox, it may be necessary to treat them differently to normal channels

## Votes/Tips

- Each post, and possibly each comment has a wallet/payment channel/partial transaction associated with it
- When upvoting, a small amount of value is transferred to the author, possibly only redeemable after a time lockout to prevent rapid cycling of the coins
- A score could be the tip value or the bitcoin days destroyed value, or some other weighting
- Some of the value also goes to the moderators if the end user is subscribed to a moderator view
- Potentially some of the value goes as a tip to the development fund
