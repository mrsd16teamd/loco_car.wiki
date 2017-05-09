## Vehicle Dynamics Model
We had a detailed dynamics model of our robot that could model tire dynamics during drift. 

* https://github.com/mrsd16teamd/loco_simulation
* Modeled based on studies in vehicle dynamics under drifting found [here](https://ddl.stanford.edu/sites/default/files/2013_Thesis_Hindiyeh_Dynamics_and_Control_of_Drifting_in_Automobiles.pdf) and [here](https://ddl.stanford.edu/sites/default/files/2011_Thesis_Beal_Applications_of_Model_Predictive_Control_to_Vehicle_Dynamics_for_Active_Safety_and_Stability.pdf). Some modifications are made to account for large sliding angles involved in our project
* Parameters are acquired from empirical system identification experiments of our 1/10 scale RC-car, such as breaking distance, incremental steering trajectory matching, etc