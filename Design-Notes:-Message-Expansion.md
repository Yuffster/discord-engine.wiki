Traditional Style
-------

I'm not a historian — this is just the style I've seen in most of the bases I've been spelunking through.  I've pieced the table together from the CircleMUD souls.c file.

<table cellpadding=10>
  <thead>
    <td>form</td>
    <td>actor</td>
    <td>target</td>
  </thead>
  <tbody>
    <tr>
      <td>name (John)</td>
      <td>$n</td>
      <td>$N</td>
    </tr>
    <tr>
      <td>subjective (he)</td>
      <td>$e</td>
      <td>$E</td>
    </tr>
    <tr>
      <td>objective (him)</td>
      <td>$m</td>
      <td>$M</td>
    </tr>
    <tr>
      <td>possessive (his)</td>
      <td>$s</td>
      <td>$S</td>
    </tr>
    <tr>
      <td>reflexive (himself)</td>
      <td>$mself</td>
      <td>???</td>
    </tr>
    <tr>
      <td>capitalization</td>
      <td>$u</td>
      <td>$U</td>
    </tr>
  </tbody>
</table>

### Limitations

 Three messages must be explicitly set, one for the actor, one for the target, and one for others.  This creates redundancy.

### Examples

* You jump over $N.  *You jump over **the lazy dog**.*
* $n jumps over you. ***The quick brown fox** jumps over you.*
* $n jumps over $N.   ***The quick brown fox** jumps over **the lazy dog**.*
* $n rakes $N with $s vicious claws! ***The quick brown fox** rakes **the lazy dog** with **its** vicious claws!*

"Gollum" style
-------

For our implementation, the aspiration is to enable one message to be sent to all players, with a straightforward format for content creators.

To do this, we use **You** and the set of second-person pronouns as actor flags, and **They** and the set of third-person neutral pronouns as the target flag.

<table cellpadding=10>
  <thead>
    <td>form</td>
    <td>actor</td>
    <td>target</td>
  </thead>
  <tbody>
    <tr>
      <td>name (John)</td>
      <td>%You</td>
      <td>%Name / %They</td>
    </tr>
    <tr>
      <td>subjective (he)</td>
      <td>%you</td>
      <td>%they</td>
    </tr>
    <tr>
      <td>objective (him)</td>
      <td>%thee</td>
      <td>%them</td>
    </tr>
    <tr>
      <td>contraction (name is)</td>
      <td>%You%'s</td>
      <td>%Name%'S / %They%'S</td>
    </tr>
    <tr>
      <td>contraction (he's)</td>
      <td>%you%'s</td>
      <td>%they%'S</td>
    </tr>
    <tr>
      <td>possessive (his)</td>
      <td>%your</td>
      <td>%their</td>
    </tr>
    <tr>
      <td>possessive (his/hers)</td>
      <td>%yours</td>
      <td>%theirs</td>
    </tr>
    <tr>
      <td>possessive (name's)</td>
      <td>%Your</td>
      <td>%Their</td>
    </tr>
    <tr>
      <td>reflexive (himself)</td>
      <td>%yourself</td>
      <td>%themself</td>
    </tr>
    <tr>
      <td>capitalization</td>
      <td colspan=2 align="center"><i>dynamic</i></td>
    </tr>
    <tr>
      <td>capitalization (first letter)</td>
      <td colspan=2 align="center">%&lt;tag&gt;%u / %&lt;tag&gt;%U</td>
    </tr>
    <tr>
      <td>capitalization (word)</td>
      <td colspan=2 align="center">%&lt;tag&gt;%lc / %&lt;tag&gt;%UC</td>
    </tr>
  </tbody>
</table>

### Capitalization

#### Dynamic

The first suitable alphabetically character following a punctuation mark (!, ., ?) will automatically be capitalized, eliminating the need for manual capitalization and allowing us to use capitalized tags for extra options. 

#### Override

To override dynamic capitalization, capitalization override operators may be used.  For example, whereas %Name might print as O'Connor, %Name%u would print as "o'Connor", %Name%UC would print as "O'CONNOR",  %name%lc as "o'connor".

###  Point-of-View Transformations

&nbsp;

#### Actor

<table cellpadding=10>
  <thead>
    <td>tag</td>
    <td>actor</td>
    <td>others</td>
  </thead>
  <tbody>
    <tr>
      <td>%s</td>
      <td>-</td>
      <td>s</td>
    </tr>
     <td>%es</td>
      <td>-</td>
      <td>es</td>
    </tr>
   <tr>
      <td>%ies</td>
      <td>y</td>
      <td>ies</td>
    </tr>
   <tr>
      <td>%is</td>
      <td>are</td>
      <td>is</td>
    </tr>
    <tr>
      <td>%has</td>
      <td>have</td>
      <td>has</td>
    </tr>
  </tbody>
</table>

#### Target

<table cellpadding=10>
  <thead>
    <td>tag</td>
    <td>target</td>
    <td>others</td>
  </thead>
  <tbody>
    <tr>
      <td>%S</td>
      <td>-</td>
      <td>s</td>
    </tr>
    <td>%ES</td>
      <td>-</td>
      <td>es</td>
    </tr>
   <tr>
      <td>%IES</td>
      <td>y</td>
      <td>ies</td>
    </tr>
   <tr>
      <td>%IS</td>
      <td>are</td>
      <td>is</td>
    </tr>
    <tr>
      <td>%HAS</td>
      <td>have</td>
      <td>has</td>
    </tr>
  </tbody>
</table>

### Limitations

* It's necessary to resort to archaic "thou" as an objective first-person pronoun in order to differentiate from the subjective "you".
* There's no clear, intuitive way to handle the target set of point-of-view transformations.

### Examples
&nbsp;

#### %You jump%s over %Name. 

* Actor: ***You** jump over **the lazy dog**.*
* Target: ***The quick brown fox** jump**s** over **you**.*
* Others:  ***The quick brown fox** jump**s** over **the lazy dog**.*

#### %You carr%ies %Name up the hill.

* Actor: ***You** carr**y** **Jill** up the hill.*
* Target: ***Jack** carr**ies** **you** up the hill.*
* Others: ***Jack** carr**ies** **Jill** up the hill.*

#### %You dance%s with %Name.

* Actor: ***You** danc**e** with **Jill**.*
* Target: ***Jack** danc**es** with **you**.*
* Others: ***Jack** danc**es** with **Jill**.*

#### %You tug%s on %your jacket and point%s at %Name with both hands.  %Name%'S overcome with desire and clearly struggle%S to keep %their composure.

* Actor: ***You** tug on **your** jacket and point at **Jill** with both hands.  **Jill's** overcome with desire and clearly struggle**s** to keep **her** composure.*
* Target: ***Jack** tug**s** on **his** jacket and point**s** at **you** with both hands.  **You're** overcome with desire and clearly struggle to keep **your** composure.*
* Others: ***Jack** tug**s** on **his** jacket and point**s** at **Jill** with both hands.  **Jill's** overcome with desire and clearly struggle**s** to keep **her** composure.*

#### %You tell%s %Name that Santa isn't real.  %they %IS overcome with grief.

* Actor: ***You** tell **Jill** that Santa isn't real.  **She** **is** overcome with grief.*
* Target: ***Jack** tell**s** **you** that Santa isn't real.  **You** **are** overcome with grief.*
* Others: ***Jack** tell**s** **Jill** that Santa isn't real.  **She** **is** overcome with grief.*

#### %You give%s %Name a pep-talk.  %Their glass is half-full!

* Actor: ***You** give **Jill** a pep-talk.  **Jill's** glass is half-full!*
* Target: ***Jack** give**s** **you** a pep-talk.  **Your** glass is half-full!*
* Others: ***Jack** give**s** **Jill** a pep-talk.  **Jill's** glass is half-full!*

#### %You give%s %Name a pep-talk.  %their glass is half-full!

(Notice how the change in capitalization affects the transformation.)

* Actor: ***You** give **Jill** a pep-talk.  **Her** glass is half-full!*
* Target: ***Jack** give**s** **you** a pep-talk.  **Your** glass is half-full!*
* Others: ***Jack** give**s** **Jill** a pep-talk.  **Her** glass is half-full!*

#### %You pull%s out a box labeled, "%Your Awesome Things," and rifle%s through it.

Capitalized differentiation of forms is most evidently useful when dealing with the second-person pronoun.  However, at this time only a contrived example is available.

* Actor: ***You** pull out a box labeled, "**Your** Awesome Things," and rifle through it.*
* Others: ***Jack** pull**s** out a box labeled, "**Jack's** Awesome Things," and rifle**s** through it.*

#### %You rake%s %Name with %your vicious claws!

* Actor: ***You** rake **Jill** with **your** vicious claws!*
* Target: ***Jack** rake**s** **you** with **his** vicious claws!*
* Others: ***Jack** rake**s** **Jill** with **his** vicious claws!*

#### %You %has a broken crown.  %Name %HAS no injuries.

* Actor: ***You** **have** a broken crown, while **Jill** **has** no injuries.*
* Target: ***Jack** **has** a broken crown, while **you** **have** no injuries.*
* Others: ***Jack** **has** a broken crown, while **Jill** **has** no injuries.*

First-Person Style
-------

By rephrasing messages in the first person from the perspective of the actor, we gain access to differentiated forms for the actor subjective and the actor objective.

While we still have to utilize case differentiation, we can avoid the use of the archaic "thou".  However, we *lose* the important case differentiation between You / you, having to resort to the nonintuitive I / i.

<table cellpadding=10>
  <thead>
    <td>form</td>
    <td>actor</td>
    <td>target</td>
  </thead>
  <tbody>
    <tr>
      <td>name (John)</td>
      <td>%I</td>
      <td>%Name</td>
    </tr>
    <tr>
      <td>subjective (he)</td>
      <td>%i</td>
      <td>%they</td>
    </tr>
    <tr>
      <td>objective (him)</td>
      <td>%me</td>
      <td>%them</td>
    </tr>
   <tr>
      <td>contraction (name is)</td>
      <td>%I%'m</td>
      <td>%Name%'s</td>
    </tr>
    <tr>
      <td>contraction (he is)</td>
      <td>%i%'m</td>
      <td>%name%'s</td>
    </tr>
    <tr>
      <td>possessive (his)</td>
      <td>%my</td>
      <td>%their</td>
    </tr>
    <tr>
      <td>possessive (name)</td>
      <td>%My</td>
      <td>%Their</td>
    </tr>
    <tr>
      <td>reflexive (himself)</td>
      <td>%myself</td>
      <td>%themself</td>
    </tr>
    <tr>
      <td>capitalization</td>
      <td colspan=2 align="center"><i>dynamic</i></td>
    </tr>
    <tr>
      <td>capitalization (first letter)</td>
      <td colspan=2 align="center">%&lt;tag&gt;%u / %&lt;tag&gt;%U</td>
    </tr>
    <tr>
      <td>capitalization (word)</td>
      <td colspan=2 align="center">%&lt;tag&gt;%lc / %&lt;tag&gt;%UC</td>
    </tr>
  </tbody>
</table>