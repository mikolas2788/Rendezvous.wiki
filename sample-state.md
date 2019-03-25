## Incomplete

```{
  entities: {
    users: {
      1: {
        id: 1,
        username: mikolas2788
        email: Ilovemycat@gmail.com
        first_name: Myron
        last_name: Yook
        profile_picture_url: 
        bio: "I am looking to network with fellow programmers."
        owned_groups: [13, 51]
        joined_groups: [13, 23, 51, 178]
        hosting_events: [19]
        attending_events: [42, 88]
      },
      2: {
        id: 2,
        username: ebokianchica286
        email: folkdance4life@gmail.com
        first_name: Stephanie
        last_name: Keller
        profile_picture_url: 
        bio: "I am a folk dancer looking for friends to dance with"
        owned_groups: 
        joined_groups: [61, 52, 88, 90]
        hosting_events: 
        attending_events: [166, 180]
      },
      3: {
        id: 3,
        username: princetonjanitor37
        email: koreanpapi27@gmail.com
        first_name: Dan
        last_name: Noh
        profile_picture_url: 
        bio: "I am a foodie looking for friends to eat with"
        owned_groups: [77]
        joined_groups: [95, 150, 317, 193]
        hosting_events: [63]
        attending_events: [12, 53]
      }
    },
    groups: {
      11: {
        id: 11,
        title: "Programmers of NYC",
        image_url: image/programmer_funny.png,
        city: New York,
        description: We are passionate programmers looking to collaborate and build Skynet. 
        creator_id: 13,
        member_count: 346,
      },
      25: {
        id: 25,
        title: "Monster Fishers",
        image_url: image/big_tuna.png,
        city: New York,
        description: We meet once a month to go tuna fishing, noobies welcome. 
        creator_id: 516,
        member_count: 289,
      }
    }
  },
    events: {
      15: {
        id: 15,
        title: "Monster Fishers",
        image_url: image/big_tuna.png,
        city: New York,
        description: We meet once a month to go tuna fishing, noobies welcome. 
        creator_id: 516,
        member_count: 289,
      },
      21: {
        title: 25,
        img_url: "blue_toucan",
        authoredChirpIds: [2],
        likedChirpIds: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}