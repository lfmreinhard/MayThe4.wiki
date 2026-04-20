card: |-
                ={
                    '$schema': "http://adaptivecards.io/schemas/adaptive-card.json",
                    type: "AdaptiveCard",
                    version: "1.5",
                    body: [
                        {
                            type: "TextBlock",
                            text: "Please choose a friend",
                            weight: "Bolder",
                            size: "Medium",
                            wrap: true
                        }
                    ],
                    actions: ForAll(
                        Topic.Var3.friends,
                        {
                            type: "Action.Submit",
                            title: item,
                            data: {
                                selectedFriend: item,
                                actionSubmitId: "friend selection"
                            }
                        }
                    )
                }
              output:
                binding:
                  actionSubmitId: Topic.actionSubmitId
                  selectedFriend: Topic.selectedFriend

              outputType:
                properties:
                  actionSubmitId: String
                  selectedFriend: String
