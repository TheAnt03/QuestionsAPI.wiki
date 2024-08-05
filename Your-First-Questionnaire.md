# The First Questionnaire
Creating your first questionnaire is super easy. You just need to create an instance of the QuestionnaireBuilder, and start asking questions. 

Attached is an example

```java
QuestionsAPI api = new QuestionsAPI(plugin);
Questionnaire questionnaire =
                    new QuestionnaireBuilder(player.getUniqueId())
                            .ask("What is your name?")
                            .ask("What is your email?")
                            .ask("How old are you?")
                            .onComplete(results -> {
                               String reply = "Thank you for answering our survey!\n";
                                      reply += "    Your answers are:\n";
                                      reply += "        Name: " + results.get(0).getAnswer() + "\n";
                                      reply += "        Email: " + results.get(1).getAnswer() + "\n";
                                      reply += "        Age: " + results.get(2).getAnswer();
                               player.sendMessage(reply);

                               if(Integer.valueOf(results.get(2).getAnswer()) >= 21) {
                                   player.sendMessage("You can drink in the USA!");
                               }
                            }).build();

            api.beginQuestionnaire(questionnaire);
```