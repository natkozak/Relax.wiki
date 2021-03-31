```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "dracula@vampire.com",
        full_name: "Count Dracula",
        channelIds: [1, 2, 3]
      },
      2: {
        id: 2,
        email: "monster0@frankenstein.com",
        full_name: "monster0",
        channelIds: [1, 3]
      },
      3: {
        id: 3,
        email: "david_kessler@werewolf.com",
        full_name: "David Kessler",
        channelIds: [2, 3]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        description: "general monster chat",
        messageIds: [1]  
      },
      2: {
        id: 2,
        name: "europe",
        description: "discussion of european hauntings goes here",
        messageIds: [6]
      },
      3: {
        id: 3,
        name: "david_kessler@werewolf.com+dracula@vampire.com",
        messageIds: [2, 5]
      },
      4: {
        id: 4,
        name: "dracula@vampire.com+monster0@frankenstein.com",
        messageIds: [3, 4]
      },
    },
    messages: {
      1: {
        id: 1,
        userId: 3,
        channelId: 1,
        createdAt: "12:04:01",
        content: "I'm an American Werewolf in London!",
      },
      2: {
        id: 2,
        userId: 3,
        channelId: 3,
        createdAt: "16:04:50",
        content: "can I be let into the europe channel",
      },
      3: {
        id: 3,
        userId: 1,
        channelId: 4,
        createdAt: "02:05:32",
        content: "I'm going to let the american into the europe chat",
      },
      4: {
        id: 4,
        userId: 2,
        channelId: 4,
        createdAt: "03:20:48",
        content: "ok",
      },
      5: {
        id: 5,
        userId: 1,
        channelId: 3,
        createdAt: "03:21:22",
        content: "yes",
      },
      6: {
        id: 6,
        userId: 3,
        channelId: 2,
        createdAt: "07:25:00",
        content: "what's up??",
      },
      
    },
    replies: {
      1: {
        id: 1,
        userId: 1,
        messageId: 6,
        createdAt: "10:30:08",
        content: "I am asleep at that time.",
      },
      2: {
        id: 2,
        userId: 3,
        messageId: 6,
        createdAt: "11:56:59",
        content: "late riser?",
      },
      3: {
        id: 3,
        userId: 1,
        messageId: 6,
        createdAt: "12:15:12",
        content: "not ... exactly",
      },
    },
  },
  ui: {
    loading: true / false,
    modal: true / false,
    replies: true / false,
    private: true / false,
    direct: true / false
  },
  errors: {
    login: ["Incorrect username/password combination"],
      messageForm: ["Message body cannot be blank"],
  },
  session: { currentUserId: 3 }
}


```