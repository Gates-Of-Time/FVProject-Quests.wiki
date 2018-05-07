{| class="wikitable sortable"
!Faction Level
!Total Faction Value
!Considers
|-
|1
|1101 and above
|Ally
|-
|2
|701 to 1100
|Warmly
|-
|3
|401 to 700
|Kindly
|-
|4
|101 to 400
|Amiable
|-
|5
|0 to 100
|Indifferent
|-
|6
|-100 to -1
|Apprehensive
|-
|7
|-700 to -100
|Dubious
|-
|8
|-999 to -701
|Threateningly
|-
|9
|-1000 and below
|Scowls
|}

```perl
sub EVENT_SAY {
	#:: Check that faction is Indifferent or better
	if ($faction <= 5) {
		if ($text=~/hail/i) {
			quest::say("I like you");
		}
	}
	else {
		quest::say("I don't like you");
	}
}
```

Example:

```perl
sub EVENT_SAY {
	if ($text=~/Deepwater tasks/i) {
		#:: Match if faction is Amiably or better
		if ($faction < 4 ) {
			quest::say("We here at the Deepwater Temple must tend to the [" . quest::saylink("Peacekeeper battlestaff") . "] and the [" . quest::saylink("Deepwater harpoon") . "] as well as other duties such as [" . quest::saylink("ocean protection") . "]. There is always something we must do.");
		}
		#:: Match if faction is Indifferent
		elsif ($faction = 5 ) {
			quest::say("There is no reason to dislike you, but we of the Deepwater Knights must see more done for our cause before we truly accept you.");
		}
		#:: Match if faction is Apprehensive or worse
		elsif ($faction > 5 ) {
			quest::say("We, the Deepwater Knights, know of your vile ways. You had best leave while you can.");
		}
	}
}
```