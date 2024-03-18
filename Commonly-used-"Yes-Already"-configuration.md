Enclosed, please find, an example of a configuration that can be copied to your YesAlready.json plugin config.

Please note, this is the highly opinionated and aggressive version. Disable unwanted "yes"s by right-clicking and disabling these in game or by holding shift.

```
{
  "$type": "YesAlready.YesAlreadyConfiguration, YesAlready",
  "Version": 1,
  "Enabled": true,
  "ForcedYesKey": 18,
  "DisableKey": 17,
  "RootFolder": {
    "$type": "YesAlready.TextFolderNode, YesAlready",
    "Name": "/",
    "Children": [
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Free Company",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Enter the estate hall?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Leave the estate hall?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Execute ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Feeding a company member's chocobo will not ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Set the loot rule for the",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "By passing on ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Contribute ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Stable your chocobo?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Placing ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Once placed",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Use a magicked stable broom to clean the stable?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Leves",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Use ten guildleve allowances to accept ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Your home point is not set to an aetheryte in this area. If you return to your current home point at any time during the levequest, you will automatically abandon the duty. Proceed?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "/Exchange \\d+ sacks of Nuts for .*/",
            "ZoneRestricted": true,
            "ZoneText": "The Crystarium",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Do you really want to trade a high-quality item?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": false,
            "Text": "Return to the nearest settlement?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": false,
            "Text": "/Return to the levemete at .*?/",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "A kupo voucher is required ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Log in",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Log in ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Log out and return to the title screen?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": false
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Glamour",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Using a glamour prism on the selected item and placing it into the glamour dresser will reset its spiritbond to 0% and condition to 100%, as well as remove customization including: signatures, materia, and most aetherial bonuses. The item will also be bound to you upon removal. Proceed?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Reassign current gear ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "You are attempting to meld additional materia to an item. If you fail, you will lose the materia. Proceed?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Use 1 glamour dispeller ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "/Repair all displayed items for \\d+ gil?/",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Restore item to its original form?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Repair all displayed items ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Purchases",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "You cannot currently equip this item. Proceed with the transaction?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Purchase ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Lower the quality of",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Your retainer will be unable to process item buyback requests",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Exchange ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "travel",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Enter the barracks?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Leave Dawn's Respite?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Return to Kugane?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextFolderNode, YesAlready",
            "Name": "Barracks",
            "Children": [
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Dismiss ",
                "ZoneRestricted": true,
                "ZoneText": "Flame Barracks",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Are you certain you wish to commence training?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Commence ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              }
            ]
          },
          {
            "$type": "YesAlready.TextFolderNode, YesAlready",
            "Name": "Gold Saucer",
            "Children": [
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Finish playing ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Play a round of ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              }
            ]
          },
          {
            "$type": "YesAlready.TextFolderNode, YesAlready",
            "Name": "Overworld",
            "Children": [
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Enter ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Proceed to ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Exit ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Board the ferry ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": false
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Leave the ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Climb Sohm Al to the Churning Mists?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Travel to Limsa",
                "ZoneRestricted": true,
                "ZoneText": "Western Thanalan",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Travel to Vesper Bay",
                "ZoneRestricted": true,
                "ZoneText": "Limsa Lominsa Lower Decks",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Fly to the Parrock?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Descend from the Dawn Throne?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Allow ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Cross the bridge?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "/Travel to .*?/",
                "ZoneRestricted": true,
                "ZoneText": "Limsa Lominsa Lower Decks",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "/Teleport to .*? for \\d+ gil?/",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Return to Entrance Square?",
                "ZoneRestricted": true,
                "ZoneText": "Chocobo Square",
                "IsYes": true
              }
            ]
          },
          {
            "$type": "YesAlready.TextFolderNode, YesAlready",
            "Name": "Raids and Areas",
            "Children": [
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Nier",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Enter the excavation tunnels?",
                    "ZoneRestricted": true,
                    "ZoneText": "Kholusia",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Exit the excavation tunnels?",
                    "ZoneRestricted": true,
                    "ZoneText": "Excavation Tunnels",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Enter the Copied Factory?",
                    "ZoneRestricted": true,
                    "ZoneText": "Excavation Tunnels",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Exit the Copied Factory?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Copied Factory",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the access point?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Tower at Paradigm's Breach",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Bozja",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Appraise the .*?\\?/",
                    "ZoneRestricted": true,
                    "ZoneText": "Gangos",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Appraise the .*?\\?/",
                    "ZoneRestricted": true,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Open the (southern front|zadnor) lockbox\\?/",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Trade (a sheaf|\\d+ sheaves) of field notes on .*? for \\d+ southern front lockbox(es)?/",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Trade (a sheaf|\\d+ sheaves) of field notes on .*? for \\d+ Zadnor lockbox(es)?/",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Trade (a sheaf|\\d+ sheaves) of field notes on .*? for \\d+ Bozjan (silver|mythril)? coin(s)?/",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Treasure Hunts",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Guess lower?",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Guess higher?",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the door?",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the treasure coffer?",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Journey through the portal? Any party members will also be transported.",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the treasure coffer? The treasure map will be lost.",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Commence the invocation?",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Gold Saucer",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Purchase a Jumbo Cactpot ticket .*/",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Leave the attraction?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Buy another ticket? It'll cost you 150 MGP.",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Buy another ticket? It'll cost you 200 MGP.",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/\\d+ MGP is required to purchase a ticket/",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Take the leap?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Claim more prizes?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Leave the attraction?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Falling City of Nym",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Board the Air Force?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Gold Saucer",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Do you wish to participate in this GATE?",
                    "ZoneRestricted": false,
                    "ZoneText": "",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Eureka",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "/Open the Pagos lockbox.*/",
                    "ZoneRestricted": false,
                    "ZoneText": "Eureka Pagos",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "If the infusion fails you will lose the materia but not the alexandrite. Proceed?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Travel to ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Ride lift ",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Exiting the area with a full inventory may result in the loss of rewards. Record progress and leave the area?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              }
            ]
          },
          {
            "$type": "YesAlready.TextFolderNode, YesAlready",
            "Name": "Dungeons",
            "Children": [
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "A Realm Reborn",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "You find a switch. Press it?",
                    "ZoneRestricted": true,
                    "ZoneText": "Sastasha",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the door to the captain's quarters?",
                    "ZoneRestricted": true,
                    "ZoneText": "Sastasha",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock Waverider Gate?",
                    "ZoneRestricted": true,
                    "ZoneText": "Sastasha",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the cultist rosary?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Tam-Tara Deepcroft",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the sealed door with a tiny key?",
                    "ZoneRestricted": true,
                    "ZoneText": "Copperbell Mines",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Pull the lift lever?",
                    "ZoneRestricted": true,
                    "ZoneText": "Copperbell Mines",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Add 12 onzes of firesand to the powder chamber?",
                    "ZoneRestricted": true,
                    "ZoneText": "Copperbell Mines",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Activate the blasting device?",
                    "ZoneRestricted": true,
                    "ZoneText": "Copperbell Mines",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Enter the aetherial flow?",
                    "ZoneRestricted": true,
                    "ZoneText": "Halatali",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Affix the magitek photocells to the terminal?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Thousand Maws of Toto-Rak",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use a tiny key to unlock the door?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the Ivy Door?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the Carnation Door?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Return to the starting point for Haukke Manor?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Read from the bloody parchment?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the Runstop Headgate?",
                    "ZoneRestricted": true,
                    "ZoneText": "Brayflox's Longstop",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Tip the Scales of Judgment?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Sunken Temple of Qarn",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Jump into the quicksand?",
                    "ZoneRestricted": true,
                    "ZoneText": "Cutter's Cry",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the magitek transporter?",
                    "ZoneRestricted": true,
                    "ZoneText": "Dzemael Darkhold",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Enter the aetherial flow?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Tam-Tara Deepcroft",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Enter the aetherial flow?",
                    "ZoneRestricted": true,
                    "ZoneText": "Amdapor Keep",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the door?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Wanderer's Palace",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Operate the valve?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Wanderer's Palace",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the imperial identification key to deactivate the barrier?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Keeper of the Lake",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place the sun sphere into the depression in the door?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Sunken Temple of Qarn",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place the moon sphere into the depression in the door?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Sunken Temple of Qarn",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place the sun sphere into the depression in the pedestal?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Sunken Temple of Qarn",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place the moon sphere into the depression in the pedestal?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Sunken Temple of Qarn",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place the star sphere into the depression in the pedestal?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Sunken Temple of Qarn",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Pull the drainage pump lever?",
                    "ZoneRestricted": true,
                    "ZoneText": "Sastasha",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the door to Silence?",
                    "ZoneRestricted": true,
                    "ZoneText": "Snowcloak",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the door to Oblivion?",
                    "ZoneRestricted": true,
                    "ZoneText": "Snowcloak",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the Swiftmake Checkgate?",
                    "ZoneRestricted": true,
                    "ZoneText": "Brayflox's Longstop",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the lantern oil?",
                    "ZoneRestricted": true,
                    "ZoneText": "Wanderer's Palace",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Activate the lift?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Praetorium",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the imperial identification key to deactivate the lock?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Praetorium",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the magitek transporter?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Praetorium",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Strap into the magitek armor?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Praetorium",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Activate the Echelon? ※All party members will join you.",
                    "ZoneRestricted": true,
                    "ZoneText": "The Praetorium",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the Porta Decumana entryway? ※All party members will join you.",
                    "ZoneRestricted": true,
                    "ZoneText": "The Praetorium",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Jump into the disposal chute?",
                    "ZoneRestricted": true,
                    "ZoneText": "Castrum Meridianum",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the incendiary #37?",
                    "ZoneRestricted": true,
                    "ZoneText": "Castrum Meridianum",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the imperial identification key to deactivate the barrier?",
                    "ZoneRestricted": true,
                    "ZoneText": "Castrum Meridianum",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the imperial identification key?",
                    "ZoneRestricted": true,
                    "ZoneText": "Castrum Meridianum",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place the stone tablet into the depression?",
                    "ZoneRestricted": true,
                    "ZoneText": "Hullbreaker Isle",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Proceed to the second stage?",
                    "ZoneRestricted": true,
                    "ZoneText": "Halatali",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Proceed to the third stage?",
                    "ZoneRestricted": true,
                    "ZoneText": "Halatali",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the sealed door with a tiny key?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Entrust yourself to the crystal ball's light?",
                    "ZoneRestricted": true,
                    "ZoneText": "Haukke Manor",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Heavensward",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Use the steel lever to repair the gate winch?",
                    "ZoneRestricted": true,
                    "ZoneText": "Dusk Vigil",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the barracks door?",
                    "ZoneRestricted": true,
                    "ZoneText": "Dusk Vigil",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Unlock the door to the lord commander's seat?",
                    "ZoneRestricted": true,
                    "ZoneText": "Dusk Vigil",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the gate?",
                    "ZoneRestricted": true,
                    "ZoneText": "Baelsar's Wall",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Activate the platform?",
                    "ZoneRestricted": true,
                    "ZoneText": "Baelsar's Wall",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Operate the security terminal?",
                    "ZoneRestricted": true,
                    "ZoneText": "Baelsar's Wall",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Proceed to the next area?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Lost City of Amdapor",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the lighthouse door?",
                    "ZoneRestricted": true,
                    "ZoneText": "Pharos Sirius",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Place a thunder egg on the altar?",
                    "ZoneRestricted": true,
                    "ZoneText": "Neverreap",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Open the door?",
                    "ZoneRestricted": true,
                    "ZoneText": "Xelphatol",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Operate the relic?",
                    "ZoneRestricted": true,
                    "ZoneText": "Xelphatol",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Operate the lift?",
                    "ZoneRestricted": true,
                    "ZoneText": "Xelphatol",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Stormblood",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Break the dragon's seal?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Swallow's Compass",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Move to a new area?",
                    "ZoneRestricted": true,
                    "ZoneText": "The Swallow's Compass",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextFolderNode, YesAlready",
                "Name": "Shadowbringers",
                "Children": [
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Proceed to Grimegrot?",
                    "ZoneRestricted": true,
                    "ZoneText": "Matoya's Relict",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Return to the Sorcerer's Interstice?",
                    "ZoneRestricted": true,
                    "ZoneText": "Matoya's Relict",
                    "IsYes": true
                  },
                  {
                    "$type": "YesAlready.TextEntryNode, YesAlready",
                    "Enabled": true,
                    "Text": "Proceed to the Wandering Well?",
                    "ZoneRestricted": true,
                    "ZoneText": "Matoya's Relict",
                    "IsYes": true
                  }
                ]
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Use the teleporter?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Leave duty?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Pull the lever and open the gate?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Utilize the shortcut?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Trigger the trap?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              },
              {
                "$type": "YesAlready.TextEntryNode, YesAlready",
                "Enabled": true,
                "Text": "Activate the terminal?",
                "ZoneRestricted": false,
                "ZoneText": "",
                "IsYes": true
              }
            ]
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "misc",
        "Children": [
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Are you certain you wish to transmute these materia?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Prepare the bed with a bag",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Send letter to ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Discard all changes?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Preserve the following item with a collectability",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Delete this letter?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Decipher ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "End group pose?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Promote ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Pursuing a new mark will result in the abandonment of your current one. Proceed?",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          },
          {
            "$type": "YesAlready.TextEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Claim ",
            "ZoneRestricted": false,
            "ZoneText": "",
            "IsYes": true
          }
        ]
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Begin the training exercise?",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Complete trade?",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Ride the elbst to ",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Repair ",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Deploy and join ",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Use 1 of your ",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Using a glamour prism ",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Discard",
        "ZoneRestricted": true,
        "ZoneText": "Maelstrom Barracks",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Save plate in current state?",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      },
      {
        "$type": "YesAlready.TextEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Lord of Verminion Command your minions, and conquer your enemies!  Are you prepared for battle?",
        "ZoneRestricted": false,
        "ZoneText": "",
        "IsYes": true
      }
    ]
  },
  "ListRootFolder": {
    "$type": "YesAlready.TextFolderNode, YesAlready",
    "Name": "/",
    "Children": [
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Gold Saucer",
        "Children": [
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Purchase a Mini Cactpot ticket",
            "TargetRestricted": true,
            "TargetText": "Mini Cactpot Broker"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Selling Cards for MGP",
            "TargetRestricted": false,
            "TargetText": "Triple Triad Trader"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Purchase a Jumbo Cactpot ticket.",
            "TargetRestricted": false,
            "TargetText": "Jumbo Cactpot Broker"
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Leves",
        "Children": [
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "Eirikur"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Guildleves",
            "TargetRestricted": true,
            "TargetText": "Moyce"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "A Cookie for Your Troubles",
            "TargetRestricted": true,
            "TargetText": "Moyce"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Yes.",
            "TargetRestricted": true,
            "TargetText": "Moyce"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "Grigge"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Blind Man's Bluff",
            "TargetRestricted": true,
            "TargetText": "Juliembert"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Yes.",
            "TargetRestricted": true,
            "TargetText": "Juliembert"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "Nyell"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "The Write Stuff",
            "TargetRestricted": true,
            "TargetText": "Ririphon"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "Nahctahr"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Eye of the Beholder",
            "TargetRestricted": true,
            "TargetText": "Ririphon"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "Keltraeng"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Yes.",
            "TargetRestricted": true,
            "TargetText": "Ririphon"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Subordinate Clause",
            "TargetRestricted": true,
            "TargetText": "Ririphon"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Red Letter Day",
            "TargetRestricted": true,
            "TargetText": "Syele"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Yes.",
            "TargetRestricted": true,
            "TargetText": "Syele"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "K'leytai"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Yes.",
            "TargetRestricted": true,
            "TargetText": "Lanquairt"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Yes.",
            "TargetRestricted": true,
            "TargetText": "Fionnuala"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Tradecraft Leves.",
            "TargetRestricted": true,
            "TargetText": "Voilinaut"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "The Mountain Steeped",
            "TargetRestricted": true,
            "TargetText": "Ahldiyrn"
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "GC",
        "Children": [
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Undertake supply and provisioning missions.",
            "TargetRestricted": true,
            "TargetText": "Storm Personnel Officer"
          },
          {
            "$type": "YesAlready.ListEntryNode, YesAlready",
            "Enabled": true,
            "Text": "Collect Reward.",
            "TargetRestricted": false,
            "TargetText": ""
          }
        ]
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "View venture report. (Complete)",
        "TargetRestricted": true,
        "TargetText": "Summoning Bell"
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Yes.",
        "TargetRestricted": true,
        "TargetText": "Mutamix Bubblypots"
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Free Company.",
        "TargetRestricted": true,
        "TargetText": "Placard"
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Purchase Land",
        "TargetRestricted": true,
        "TargetText": "Placard"
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Plant Seeds",
        "TargetRestricted": true,
        "TargetText": "Glade Flowerpot"
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Harvest Crop",
        "TargetRestricted": true,
        "TargetText": "Glade Flowerpot"
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Tend Crop",
        "TargetRestricted": true,
        "TargetText": ""
      },
      {
        "$type": "YesAlready.ListEntryNode, YesAlready",
        "Enabled": true,
        "Text": "Retire to an inn room.",
        "TargetRestricted": true,
        "TargetText": "Otopa Pottopa"
      }
    ]
  },
  "TalkRootFolder": {
    "$type": "YesAlready.TextFolderNode, YesAlready",
    "Name": "/",
    "Children": [
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Leves",
        "Children": [
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Eirikur"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Moyce"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Chantine"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Keltraeng"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Ahldiyrn"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Grigge"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Juliembert"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Ririphon"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Nahctahr"
          }
        ]
      },
      {
        "$type": "YesAlready.TextFolderNode, YesAlready",
        "Name": "Gold Saucer",
        "Children": [
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "GATE Keeper"
          },
          {
            "$type": "YesAlready.TalkEntryNode, YesAlready",
            "Enabled": true,
            "TargetText": "Mini Cactpot Broker"
          }
        ]
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Summoning Bell"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Delivery Moogle"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Mutamix Bubblypots"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Cactpot Cashier"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Perky Piggy"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Chirpy Chocobo"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Glamour Dresser"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Placard"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Lizbeth"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Syele"
      },
      {
        "$type": "YesAlready.TalkEntryNode, YesAlready",
        "Enabled": true,
        "TargetText": "Lanquairt"
      }
    ]
  },
  "DesynthDialogEnabled": true,
  "DesynthBulkDialogEnabled": true,
  "MaterializeDialogEnabled": true,
  "MateriaRetrieveDialogEnabled": true,
  "ItemInspectionResultEnabled": true,
  "ItemInspectionResultRateLimiter": 1,
  "RetainerTaskAskEnabled": true,
  "RetainerTaskResultEnabled": false,
  "GrandCompanySupplyReward": true,
  "ShopCardDialog": true,
  "JournalResultCompleteEnabled": true,
  "ContentsFinderConfirmEnabled": false,
  "ContentsFinderOneTimeConfirmEnabled": false,
  "InclusionShopRememberEnabled": false,
  "InclusionShopRememberCategory": 4,
  "InclusionShopRememberSubcategory": 1
}
```