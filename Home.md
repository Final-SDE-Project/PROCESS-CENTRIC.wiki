#Process-Centric Service
This service serves all requests coming directly from users (from application interface). These are the gateway to all other modules/services in an application context. This layer is doing nothing but redirecting a request to a proper underlying service or a set of services.

WSDL Location: https://sde-pc.herokuapp.com/ws/pc?wsdl

##Methods
* public List<Person> readPersonList();
* public Person readPerson(Long id);
* public void updatePerson(Person person);
* public Person createPerson(Person person);
* public void deletePerson( Person person);
* public List<HealthMeasureHistory> readPersonHistory( Long idPerson, String measureType);
* public List<String> readMeasureTypes();
* public HealthMeasureHistory readPersonMeasure( Long idPerson, String measureType, Long mid);
* public HealthMeasureHistory savePersonMeasure( Long id, HealthMeasureHistory healthMeasureHistory);
* public HealthMeasureHistory updatePersonMeasure(Long id, HealthMeasureHistory healthMeasureHistory);
* public MeasureDefinition readMeasureType(String measureType);
* public List<HealthMeasureHistory> readMeasureHistoriesByDate(Long idPerson, String measureType, Date before, Date after);
* public Goal updateGoal(Goal goal);
* public List<String> readGoalList(Long id);
* public List<String> readLatestGoalList(Long id);
* public Goal saveGoal(Goal goal);
* public String readBmi(double weight, double height);
* public String readQuote();
* public String readGoalStatus(Person person, String measureType);
* public String readSteps(Person person, int days);
* public String updateIdealWeight(Person person);
* public String readBigWeightChange(Person person);
* public String readMeasureReminder(Person person);
* public String readGoalReminder(Person person);
