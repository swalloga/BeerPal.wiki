## Sample State
    { 
      entities: {  
        beers: {  
          1: {  
            id: 1,  
            name: "Guiness",  
            description: "Guinness stout is made from water, barley, roast malt extract, hops, and brewer's yeast. A portion of the barley is roasted to give Guinness its dark colour and characteristic taste.",  
            price: 5,  
            abv: 4.2,  
            barIds: [11, 25]  
          },  
          2: {
            id: 2,
            name: "Bud Light",
            description: "Bud Light is brewed using a blend of premium aroma hop varieties, both American-grown and imported, and a combination of barley malts and rice. Its superior drinkability and refreshing flavor makes it the world's favorite light beer.",
            price: 5,
            abv: 4.3,
            barIds: [11, 25]
          },
          3: {
            id: 3,
            name: "Heineken",
            description: "Heineken Lager Beer (Dutch: Heineken Pilsener), or simply Heineken (Dutch pronunciation: [ˈɦɛinəkən]) is a pale lager beer with 5% alcohol by volume produced by the Dutch brewing company Heineken International. Heineken is well known for its signature green bottle and red star.",
            price: 5,
            abv: 5,
            barIds: [11, 25]
          }
        },
        users: {
          11: {
            id: 11,
            username: "prisonMike",
            beersLeft: 7,
            preferredCity: "Scranton",
            name: "Michael Scott",
            companyName:"Dunder Mifflin",
          },
        bars: {
          5: {
            id: 5,
            name: "Applebees",
            address: '99 dundies road',
            cityId: 1,
            latitude: 41.409,
            longitude: 75.662,
          },
        cities: {
          1: {
            id: 1,
            name: "Scranton",
            latitude: 41.409,
            longitude: 75.662,
          },
        reservations: {
          1: {
            id: 1,
            userId: 11,
            beerId: 1,
            date: "2018/11/8"
            time: "6:00"
          },
        favorites: {
          1: {
            id: 1,
            userId: 11,
            barId: 5,
          },
         }
        },
         ui: {
          loading: true/false
         },
         errors: {
           login: ["Incorrect username/password combination"],
         },
         session: { currentUserId: 5 }
    }