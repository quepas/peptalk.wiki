* Format tag [`"pep"`]
* Format version [`uint16_t`]
* Number of profile traces N [`uint16_t`]
* Has instruction address flag [`bool`]
* 1..N profile traces:
  * Trace start tag [`"@start"`]
  * Trace header
    * Header size HS [`uint16_t`]
    * Header content of size HS [`HS * sizeof(char)`]
  * List of performance events
    * Number of events NE [`uint8_t`]
    * 1..NE performance events
      * Event length EL [`uint8_t`]
      * Event content [`EL * sizeof(char)`]
  * Trace end tag [`"@end"`]
