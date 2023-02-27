* **ap**: _dict_. Basic information
  * **d**: _int_.
  * **l**: _int_.
* **ti**: _array of dict_. The time-based dynamic
  * **i**: _int_. The index of the image to use. You can use multiple times the same image and store it once.
  * **t**: _float_. The time when to change. It is between 0 and 1, 0 being 0:00, 0.25 is 6:00, 0.5 is 12:00, etc.
* **si**: _array of dict_. The solar-based dynamic
  * **i**: _int_. The index of the image to use. You can use multiple times the same image and store it once.
  * **a**: _float_.
  * **z**: _float_.