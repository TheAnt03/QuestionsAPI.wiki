# The First Questionnaire
Creating your first questionnaire is super easy. You just need to create an instance of the QuestionnaireBuilder, and start asking questions. 

Attached is an example

```java
QuestionsAPI api = new QuestionsAPI(plugin);
Questionnaire questionnaire =
        new QuestionnaireBuilder(player.getUniqueId(), plugin)
                .ask("name", "What is your name?")
                .ask("email", "What is your email?")
                .ask("age", "How old are you?")
                .setTimeout(15, "You took forever to respond, so I am closing this survey") // Optional
                .onComplete(results -> {
                    String reply = "Thank you for answering our survey!\n";
                    reply += "    Your answers are:\n";
                    reply += "        Name: " + results.get("name").getAnswer() + "\n";
                    reply += "        Email: " + results.get("email").getAnswer() + "\n";
                    reply += "        Age: " + results.get("age").getAnswer();
                    player.sendMessage(reply);
    
                    if(Integer.valueOf(results.get("age").getAnswer()) >= 21) {
                        player.sendMessage("You can drink in the USA!");
                    }
                }).build();

api.beginQuestionnaire(questionnaire);
```