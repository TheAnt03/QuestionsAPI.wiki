# How do I validate my input???

In the QuestionsAPI, there is an easy way to create class files that allow you to validate input.

To do this, create a new class, and implement the Validator interface.

You will have to fill out the two methods `validate(String input)` and `getError()` to your liking.

As an example, I made 2 Validator classes that validate someones email, and their age.

EmailValidator:
```java
public class EmailValidator implements Validator {
    // https://stackoverflow.com/questions/8204680/java-regex-email for the regex
    private final Pattern EMAIL_REGEX =
            Pattern.compile("^[A-Z0-9._%+-]+@[A-Z0-9.-]+\\.[A-Z]{2,6}$", Pattern.CASE_INSENSITIVE);

    @Override
    public boolean validate(String input) {
        Matcher matcher = EMAIL_REGEX.matcher(input);

        return matcher.matches();
    }

    @Override
    public String getError() {
        return "Your email is invalid";
    }
}
```

AgeValidator:
```java
public class AgeValidator implements Validator {
    String error;

    @Override
    public boolean validate(String input) {
        this.error = "You must be 18+ to play this server!";

        if(!input.matches("-?\\d+")) {
            this.error = "Age must be a number!";
            return false;
        }

        int age = Integer.parseInt(input);
        return age >= 18;
    }

    @Override
    public String getError() {
        return this.error;
    }
}
```


and to implement it, I will modify the code from the first tutorial:
```java
QuestionsAPI api = new QuestionsAPI(plugin);
Validator emailValidator = new EmailValidator();
Validator ageValidator = new AgeValidator();

Questionnaire questionnaire =
        new QuestionnaireBuilder(player.getUniqueId(), plugin)
                .ask("name", "What is your name?")
                .ask("email", "What is your email?", emailValidator)
                .ask("age", "How old are you?", ageValidator)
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