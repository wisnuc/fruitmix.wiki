
# Preconditions for Testing

### Defautl Parameters
  + Default Users: 
    - `alice`     // first user & admin
    - `bob`       // admin
    - `charlie`   // normal user
    - `david`     // normal user
    - `emily`     // normal user
    - `frank`     // normal user
    - `george`    // normal user
    - `henry`     // normal user
    - `ian`       // normal user
    - `jane`      // normal user
    - `kate`      // normal user

  + Default Drivers: 
  ```
    let drives = [
      {
        // one owner & empty writelist & empty readlist
        label: 'Alice home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: aliceHome,
        owner: [ aliceUUID ],
        writelist: [],
        readlist: [],
        cache: true
      },
      {
        // one owner & empty writelist & one user in readlist
        label: 'Bob home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: bobHome,
        owner: [ bobUUID ],
        writelist: [],
        readlist: [ aliceUUID ],
        cache: true
      },
      {
        // one owner & empty writelist & two users in readlist
        label: 'Charlie home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: charlieHome,
        owner: [ charlieUUID ],
        writelist: [],
        readlist: [ aliceUUID, bobUUID ],
        cache: true
      },
      {
        // one owner & one user in writelist & empty readlist
        label: 'David home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: davidHome,
        owner: [ davidUUID ],
        writelist: [ bobUUID ],
        readlist: [],
        cache: true
      },
      {
        // one owner & one user in writelist & one user in readlist
        label: 'Emily home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: emilyHome,
        owner: [ emilyUUID ],
        writelist: [ bobUUID ],
        readlist: [ aliceUUID ],
        cache: true
      },
      {
        // one owner & one user in writelist & two users in readlist
        label: 'Frank home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: frankHome,
        owner: [ frankUUID ],
        writelist: [ bobUUID ],
        readlist: [ aliceUUID, charlieUUID ],
        cache: true
      },
      {
        // one owner & two users in writelist & empty readlist
        label: 'George home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: georgeHome,
        owner: [ georgeUUID ],
        writelist: [ aliceUUID, bobUUID ],
        readlist: [],
        cache: true
      },
      {
        // one owner & two users in writelist & one user in readlist
        label: 'Henry home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: henryHome,
        owner: [ henryUUID ],
        writelist: [ aliceUUID, bobUUID ],
        readlist: [ charlieUUID ],
        cache: true
      },
      {
        // one owner & two users in writelist & two users in readlist
        label: 'Ian home',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: ianHome,
        owner: [ ianUUID ],
        writelist: [ aliceUUID, bobUUID ],
        readlist: [ charlieUUID, davidUUID ],
        cache: true
      },
      {
        // empty label
        label: '',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: janeHome,
        owner: [ janeUUID ],
        writelist: [],
        readlist: [],
        cache: true
      },
      {
        // messy label
        label: '@$%$$34445#$^#23',
        fixedOwner: true,
        URI: 'fruitmix',
        uuid: kateHome,
        owner: [ kateUUID ],
        writelist: [],
        readlist: [],
        cache: true
      }
    ]
  ```