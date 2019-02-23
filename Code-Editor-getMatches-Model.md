      {
        "_id": string,
        "comments": string,
        "credibility": float,
        "hash": string,
        "initData": {
          "cargoCount": int,
          "hatchCount": int
        },
        "matchData": {
          "climbData": {
            "interval": float,
            "level": int,
            "timeStamp": float
          },
          "defenseData": {
            "defense": [
              {
                "interval": float,
                "timeStamp": float
              }
            ],
            "fieldCrossings": [
              {
                "timeStamp": float
              }
            ]
          },
          "lineData": {
            "level": int,
            "timeStamp": float
          },
          "scoreData": [
            {
              "failed": bool,
              "intervalNoFail": float,
              "intervalWithFail": float,
              "objectType": string,
              "scoreType": string,
              "timeStamp": float
            }
          ]
        },
        "matchNumber": int,
        "matchType": string,
        "raw": string,
        "sourceTeam": int,
        "targetTeam": int,
        "tbaData": {},
        "timeStamp": int,
        "date": Date,
        "times": {
          "DF": float,
          "L": float,
          "C": float,
          "C_CS": float,
          "TC_CS": float,
          "FC_CS": float,
          "H_CS": float,
          "TH_CS": float,
          "FH_CS": float,
          "C_R1": float,
          "TC_R1": float,
          "FC_R1": float,
          "H_R1": float,
          "TH_R1": float,
          "FH_R1": float,
          "C_R2": float,
          "TC_R2": float,
          "FC_R2": float,
          "H_R2": float,
          "TH_R2": float,
          "FH_R2": float,
          "C_R3": float,
          "TC_R3": float,
          "FC_R3": float,
          "H_R3": float,
          "TH_R3": float,
          "FH_R3": float,
          "N": float
        },
        "counts": {
          "DF": int,
          "FC": int,
          "L": int,
          "C": int,
          "C_CS": int,
          "FC_CS": int,
          "H_CS": int,
          "FH_CS": int,
          "C_R1": int,
          "FC_R1": int,
          "H_R1": int,
          "FH_R1": int,
          "C_R2": int,
          "FC_R2": int,
          "H_R2": int,
          "FH_R2": int,
          "C_R3": int,
          "FC_R3": int,
          "H_R3": int,
          "FH_R3": int
        },
        "scoring": {
          "L": int,
          "C": int,
          "C_CS": int,
          "H_CS": int,
          "C_R1": int,
          "H_R1": int,
          "C_R2": int,
          "H_R2": int,
          "C_R3": int,
          "H_R3": int
        }
      }