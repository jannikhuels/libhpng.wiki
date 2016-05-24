### The required model file

The model to be read in has to be an XML file which fulfils the requirements of the XMLSchema definition.
Additional to this schema, you can find a rough overview here. A general knowledge of hybrid petri nets is required.

The root XML element has to be  &lt;HPnG&gt;. Within this root there can and should be the 3 kinds of model objects &lt;places&gt;, &lt;transitions&gt; and &lt;arcs&gt;.

Within the &lt;places&gt; section there can be an arbitrary number of &lt;DiscretePlace&gt; and &lt;ContinuousPlace&gt; elements. Both should contain the unique attribute "id".

Discrete Places should also contain the attribute "marking" which implies the number of tokens of this place in the initial state and its value has to be convertible to an Integer value.

Continuous Places should have the attibutes "capacity" for the place's maximum fluid capacity and "level" for the fluid level of the place in the initial state, both values have the be convertible to Double values.


Within the &lt;transitions&gt; section there can be 5 kinds of transitions: &lt;ImmediateTransition&gt;, &lt;DeterministicTransition&gt;, &lt;GeneralTransition&gt;, &lt;ContinuousTransition&gt; and &lt;DynamicContinuousTransition&gt;. Transitions should also contain an "id" attribute.

Immediate, deterministic and general transitions have the attributes "weight" (Double) and "priority" (Integer) for resolving conflicts. In addition deterministic transitions need the attribute "discTime" as Double compatible value for their time to fire after enabling.

General transitions also need the attribute "policy" which can have one of the values "resume", "repeatdifferent" or "repeatidentical", defining what happens to the enabling time when a general transition is disabled and enabled again. Furthermore the attribute "cdf" defines the cumultative distribution function for the firing of the transition and depending on this attribute different sub XML elements of the type &lt;parameter&gt; are needed with the attributes "name" and "value". See the list for all parameters needed.

Continuous transitions should have a "rate" attribute (Double) and dynamic continuous transitions need the sub elements &lt;pid&gt; with the attribute "coef" (for weighting) and containing the id of the referenced continuous transition.
