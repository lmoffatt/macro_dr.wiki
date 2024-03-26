Here we build a Conformational model. 

We do in the following way: 

```c++
Maybe_error<Conformational_model_standarized> make_Conformational_model_standarized(
    Agonist_dependency_map &&t_agonist_map,
    std::vector<Conformational_change_label> &&t_scheme,
    std::vector<Conformational_interaction> &&t_interactions,
    std::vector<Conductance_interaction> &&t_conductance,
    std::map<Conformational_change_label,Conformation_change_standard_state> &&t_standard_states);

struct Agonist_dependency_map
    : public Constant<
          Agonist_dependency_map,
          std::map<Conformational_change_label, Agonist_dependency>> {};


```
So, we have 

t_agonist_map--> a map indicating the agonist dependence of each conformational change. 

t_scheme --> the vector of conformational changes. There could be several conformational changes of the same name and they are referred by their index.

t_interactions --> the vector of all the conformational interactions that ocurred in this conformational model. 

t_conductance--> we model the conductance as an extremely fast conformational change (like transporting few ions across the membrane) much faster than any other change so we do not bother to model its dynamics, we take it as it reaches equilibrium instantaneously. The conductance is subject to conformational interactions as any other conformational change. 



 

