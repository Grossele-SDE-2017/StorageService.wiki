# StorageService Wiki!

## Person 

   ` public Person readPerson( int id);`


`    public int addPerson(Person person);`

    
   ` public int updatePerson(Person person);`

   
`    public int deletePerson(int id);`
    
A set of methods to get, create, modify or delete a person
    
## Place
    
    public List<Place> getPlaces( int pId,String typePlace);
    
 
    public List<Place> getSomePlaces(int pId, String typePlace, int nPlace);
    
   
    public List<Place> getLastPlace(int pId);
    

    public Place getLastPlaceByType(int pId, String typePlace);
    

    public Place readPlace(int pId, String typePlace, int mId);
    
   
    public int addPlace(int pId, Place place);

    public int updatePlace(int pId, Place place);
    
   
    public int deletePlace(int id);
    
    
## PlaceType 
    

    public List<PlaceType> getPlaceTypeList();
    

    public PlaceType readPlaceType(int id);
    

    public int getIdPlaceTypeByType(String type);
    
    
    ## Suggestion 
    

   ` public List<Suggestion> getSuggestions(int pId);`

    `public List<Suggestion> getSuggestion(int pId, String typePlace);`
    

    public Suggestion readSuggestion(int pId, String typePlace, int gId);
    

    public int addSuggestion(int pId, Suggestion suggestion);


    public int updateSuggestion(int pId, Suggestion suggestion);
    

    public int deleteSuggestion( int id);
    

    public Suggestion getSuggestionByTitle(int pId, String title);

    
    
## Adaptor Weather 

  `  public String getWeatherInformationByCity(String city);`

Interface to the external adaptor for the weather in a location

##  Adaptor Motivation 
  
   ` public String getQuote();`

 
   ` public String getQuote2();`

Interface to the external adaptor for the motivational phrases