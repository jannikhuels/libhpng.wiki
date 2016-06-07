The model checking functions of the libhpng require an input of a SMC formula definition by the user. The structure and rules for this input are as follows:

* The input has to begin with a point in time for which the formula should be checked. This time specification has to be of the form "x.x:" (for example "3.0:" ). The decimal point has to be included and a colon has to follow.
* After the time specification there has to be one of the following expressions:
	1. "P=?" for the calculation of the mean value of all simulations and the corresponding confidence interval. The interval can have a specified width determining the number of runs or the number of runs can be set instead. Furthermore the confidence level has to be specified. 
	2. "P~x.x" where "~" has to be replaced by "<", "<=", "=", ">" or ">=" (for example "P\<0.5" or "P\>=0.1\"). This expression is used for hypothesis testing.
* The expression is followed by a SMC formula surrounded by brackets "(" and ")". Brackets can be nested arbitrarily. Allowed types of formulas are as follows, where Φ1 and Φ2 are SMC formulas again.

	1. Simple atomic property (see below)
	2. Negation "!Φ1"
	3. Conjunction "AND(Φ1, Φ2)"
	4. Disjunction "OR(Φ1, Φ2)"
	5. _Until_ fromula "U[t1, t2](Φ1, Φ2)" where t1 and t2 are the time bounds that have to be of the form "x.x".

- Atomare Eigenschaften, "id" sei je nach Eigenschaft eine Place ID, Transition ID oder Guard Arc ID und "~" kann "<", "<=", "=", ">" oder ">=" sein
	
	1. Vergleich Fluid Level Continuous Place "fluidlevel('id')~x.x" (Dezimalzahl)
 	2. Vergleich Drift Continuous Place "drift('id')~x.x" (Dezimalzahl)
	3  Upper Boundary erreicht Continuous Place "uboundary('id')
	4. Lower Boundary erreicht Continuous Place "lboundary('id')
	5. Vergleich Anzahl Tokens Discrete Place "tokens('id')~x" (Ganzzahl ohne Dezimalpunkt)
	6. Transition enabled Status "enabled('id')"
	7. Vergleich Clock Deterministic Transition "clock('id')~x.x" (Dezimalzahl)
	8. Vergleich Anzahl Firings General Transition "firings('id')~x" (Ganzzahl)
	9. Guard Arc Condition erfüllt "condition('id')"
