= Sum Payoff Function, a.k.a. "Cournot" =

== Overview ==
With this payoff function, the game takes into account a combination of players' strategies in calculating individual payoffs.  Here is a snippet from a config file using the '''sum''' payoff function:

{|
|'''payoffFunction'''
|	'''type'''
|	name
|	A
|	sMin
|	sMax
|-
|'''sum'''
|	'''public_goods'''
|	pg1
|	1.2
|	0
|	25
|-
|sum
|	public_goods
|	pg1
|	1.1
|	0
|	25
|-
|sum
|	public_goods
|	pg1
|	0.9
|	0
|	25
|-
|sum
|	public_goods
|	pg1
|	0.8
|	0
|	25
|-
|sum
|	public_goods
|	pg1
|	1.2
|	0
|	50
|}


The variable "A" alters the payoff formula.  Currently one  calculation is available for use with this payoff function; this is selected in the config with the enum "type". (''At least two more sum payoff function '''types''' used in Cournot games, along with arbitrary-scripted payoff functions will be released soon'')

{|
|payoffFunction
|	'''type'''
|	name
|	A
|	sMin
|	sMax
|-
|sum'''
|	'''public_goods'''
|	pg1
|	1.2
|	0
|	25
|}


=== Public Goods Payoff Function ===
* Payoff Function enum: "sum"
* Type enum: "public_goods"

[[https://latex.codecogs.com/gif.latex?%5CPi_i%20%3D%20%5Cleft%20%28%20sMax-s_i%20%5Cright%20%29%20&plus;%20%5Cleft%20%28%20%5Cfrac%7BA%7D%7Bn%7D%20%5Cright%20%29%5Cleft%20%28%20%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%20s_i%20%5Cright%29]]

----
== Compatible Strategy Selectors == 
The strategy selectors successfully tested with the sum payoff function include [wiki:SumPayoffFunction#Bubbles bubbles], [wiki:SumPayoffFunction#Heatmap2D heatmap2d], and [wiki:SumPayoffFunction#Pure pure].  Highlighted cells in the config table examples note changes between discrete and continuous config setups for each strategy selector if both methods are compatible.

=== Bubbles ===
This is perhaps the most intuitive strategy selector for a Sum game.  With it, subjects select actions via mouse (or arrow-key), moving their action location along the x-axis (note the rectangle selector, this marks the choice made by this player). The payoff received is a function ([wiki:SumPayoffFunction#PublicGoodsPayoffFunction described above]) of one's own strategy choice and the choices of all the other participants in the group. The current payout is denoted by the vertical height of one's dot. The images below are from the vantage point of player Green, note the Green dot is relatively large. 
 - The Boolean variable [wiki:Bubbles#Interface potential] helps visualize the function. 

(For more information on bubbles, visit the [wiki:Bubbles Bubbles selector page].)


'''Figure''' - Below are screenshots from a Cournot game using the Bubbles sector. The image on the left is in discrete time (note the light blue progress bar -- this subperiod is about halfway through).  The image on the right is in continuous time (note the "Seconds left:" clock - the period ends when this counts down to zero). 


[[Image(cournot_bubbles_graph2.PNG, 49%)]][[Image(cournot_bubbles_graph.PNG, 49%)]]


----
=== Heatmap2D ===


With the Heat Map selector, users choose their strategy by mouse or arrow-key along the y-axis, up-&-down, over a rainbow hued heatmap. The user's matched player actions are noted by the black line along the x-axis - with that instant's payoff noted by the heatmap color beneath the black dot. ''(For more information on heatmap2d, visit the [wiki:heatmap2d wiki page].)''


'''Description of Graphical User Interface'''
 - The payoff chart to the right of the heatmap (bottom-right of client window) records the subject's flow payoff over time. Recorded on the payoff chart are both one's own payoffs (Labeled: YOU), and payoff flows given to the player(s) they are matched with (Labeled: OTHER).
 - In the upper-right-hand corner of the client window is a strategy record chart. It records both one's own strategy (labeled YOU) and the other player(s) choices (labeled OTHER) over time. 
 -In the upper-left-hand corner is a space reserved for a second heatmap, used with !HeatmapBoth.


The strategy selector "heatmap2d" requires an additional column in the config to be functional, as shown in the example configs below. The column is named matrixDisplay, and the value put into each cell in this column is an enum having three possible values:
 * '''!HeatmapSingle''' - Here, subjects see the heatmap shown above (see far-right screenshot below).  
 * '''!HeatmapBoth''' - Here, in addition to one's own heatmap, the user sees the active portion of the other player(s)' heatmap in the upper left-hand portion of their screen.  
    * '''Important Note on Groupings & !HeatmapBoth''' - Unless the experimenter has the [wiki:Grouping groupings settings] set-up so that one user is playing against one other opponent, it probably doesn't make sense to use !HeatmapBoth. If the user is playing against a population (if the user is playing against the strategy combination of more than one player), then the information in the "other" heatmap in the upper-left represents a potentially complicated amalgamation of strategies defined by the sum payoff function which, if not explained clearly to a subject, may not make sense. Thus use carefully. 
 * '''Corners''' - Here, the heatmap is not defined. Users only see the payoffs at the extreme corners of the regular heatmap. 


Below is an example config table for the continuous time public goods game,

||period||	paid||	length||	subperiods||	percentChangePerSecond||	groupSize||	payoffFunction||	name||	min||	max||	Aa||	Ab||	Ba||	Bb||	'''mixed'''||	'''selector'''||	'''matrixDisplay'''||	'''showHeatmapLegend'''||
||1||	TRUE||	60||	1||	NaN||	1||	matrix2x2||	first||	0||	17||	10||	0||	18||	4||	'''TRUE'''||	'''heatmap2d'''||	'''!HeatmapSingle'''||	'''TRUE'''||
||2||	TRUE||	60||	1||	NaN||	1||	matrix2x2||	first||	0||	17||	10||	0||	18||	4||	TRUE||	'''heatmap2d'''||	'''!HeatmapBoth'''||	'''TRUE'''||
||3||	TRUE||	60||	0||	NaN||	1||	matrix2x2||	first||	0||	17||	10||	0||	18||	4||	TRUE||	'''heatmap2d''' ||	'''corners''' ||	'''TRUE''' ||


'''Figure''' - from left to right, each screenshots shows periods one-through-three of the config table above. The far left image uses '''!HeatmapSingle''', the middle is for '''!HeatmapBoth''', and the far right is for '''corners'''.

[[Image(wiki:ConG_Dilemma:Screenshot-CONG - client_1 test.png, 32%)]][[Image(wiki:ConG_Dilemma:Screenshot-CONG - client_1 test.2.png, 32%)]][[Image(wiki:ConG_Dilemma:Screenshot-CONG - client_1 test.3.png, 32%)]]



=== Pure ===

With the "Pure" strategy selector, users choose from only two extreme actions, '''''sMin''''' & '''''sMax'''''. Subjects see a familiar two-by-two matrix with payoffs for strategy combinations (note this game is from an as of yet unreleased Cournot game). Note that the pure action selector probably does not make much sense for use with existing types of Sun payoff functions. 


Although this selector works for Sum games, it is perhaps not the best option, since mixed strategies are not available. 


''(For more information on pure, visit the [wiki:Pure Pure wiki page].)''


'''Figures''' - the screenshots below are from discrete (left) and continuous time (right) experiments. Note that these 2x2 payoff matrix converts the sum payoff function's payoffs into values. The pure selector is probably an unwise choice of selector for a sum payoff function game - subjects should be given a spectrum of actions to choose from.  


[[Image(cournot_pure_discrete_graph.PNG, 49%)]] [[Image(cournot_pure_continuous_graph.PNG, 49%)]]

----
