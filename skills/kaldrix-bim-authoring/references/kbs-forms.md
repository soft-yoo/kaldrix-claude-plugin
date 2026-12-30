# One floor in two KBS forms

Follow the [review workflow](review-building-script.md). Inspect the project first. For creation,
send **one** of the first two documents as `source` to `preview_operation`. Never run both.
Keep project IDs, the inspected version and the designated empty building ID outside the source.

## Describe the desired model

“Zaprojektuj parter 10 × 8 m z kuchnią po lewej i salonem po prawej.” Use a declaration when
the user wants the whole layout. Here the user has also agreed to the wall thicknesses, height,
partition position and door dimensions. Confirm missing dimensions for another project.

```kbs
kbs 1
model {
    let split = 4m
    building House {
        outline 10m 8m wall 24cm
        floor Ground "Parter" height 2.8m {
            partition W1 from $split 12cm to $split 7.88m thickness 12cm
            door D1 on W1 center 2m width 90cm height 210cm
            label at 2m 3m "Kuchnia"
            label at 7m 3m "Salon"
        }
    }
}
```

## Specify an ordered construction sequence

“Wyznacz obrys, dodaj parter, podziel go ścianą, wstaw drzwi i nazwij pokoje.” Each command can
refer to preceding steps. The new partition exists before the door is added.

```kbs
kbs 1
change new House {
    let split = 4m
    outline 10m 8m wall 24cm
    floor Ground "Parter" height 2.8m
    partition W1 from $split 12cm to $split 7.88m thickness 12cm
    door D1 on W1 center 2m width 90cm height 210cm
    label at 2m 3m "Kuchnia"
    label at 7m 3m "Salon"
}
```

In this example both previews should produce five walls and one door. The door centre is 2 m
along W1 and its first edge is 1.55 m along W1. Check the returned areas for Kuchnia and Salon
before offering a save. Never transfer measured results from an example to the user's project.

## Set a full-height partition

“Parter bez stropu konstrukcyjnego, ze ścianą działową na pełną wysokość.” Use this alternative
only when the user confirms a single storey and a top surface without a structural slab.
The optional partition height is a literal. Do not bind it to a variable.

```kbs
kbs 1
model {
    building House {
        outline 10m 8m wall 24cm
        floor Ground "Parter" height 2.8m ceiling surface {
            partition W1 from 4m 12cm to 4m 7.88m thickness 12cm height 2.8m
        }
    }
}
```

## Edit an existing building

“Zmień obrys na 12 × 8 m.” For an eligible rectangular building replace the example building UUID
and version with the inspected values. Send the same version as `expectedModelVersion`. For a bound
sketch dimension inspect the editable parameter first. Never recreate the building to make an edit.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    resize 12m 8m
}
```

“Dodaj domyślny dach.” Inspect the existing building and its highest floor. Verify that the
floor has no roof and the live `roof` description supports this form. Replace both UUIDs and the
version. Preview this separately from any resize. Show the resolved roof before saving.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    roof default on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c"
}
```

## Insert openings on a saved wall

“Dodaj drzwi i okno na tej ścianie.” Inspect the wall and its floor. Check both aliases against
the current sketch. Substitute the inspected building, wall and version. Preview the two openings
together. Check the host, both centres and sizes, and two added openings. Ask for one decision.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    door D2 on "474a636a-a421-4d70-ab3e-a59560230606" center 2m width 90cm height 210cm
    window O2 on "474a636a-a421-4d70-ab3e-a59560230606" center 5m width 120cm height 140cm sill 90cm
}
```

## Change the quantity takeoff

“Włącz podłogę i wyłącz sufit parteru z obmiaru.” Inspect the storey and replace the example
UUIDs and version. Verify that both settings need to change. Each floor and kind pair occurs
once. Preview the whole change. Both surfaces remain in place. Check their quantity status and
any affected estimate after saving.

```kbs
kbs 1
change building "0aebbcea-8c28-402e-a93a-7965035273b2" version 7 {
    takeoff FLOOR on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" include
    takeoff CEILING on "3b7eb8c9-dc54-4025-bfd4-9b035d3b801c" exclude
}
```

## Check a condition without changing the layout

“Kuchnia musi mieć co najmniej 30 m².” Include this separate document in `rules` with the proposal.
The exact room name matters. The new kitchen above measures 27.824 m², so the new violation blocks
saving. Report the 2.176 m² shortfall. Ask which dimension may change and keep the rule on retry.

If the user chooses to shift the partition 50 cm to the right in this unsaved proposal, change
`let split = 4m` to `let split = 4.5m` in the same form. Preview it again from the original project.
Check both rooms. In this example the kitchen reaches 31.584 m² and the living room shrinks to
39.104 m². The minimum now passes. An accepted design choice still needs a separate save decision.

```kbs
kbs 1
rule KitchenMinimum error {
    require room "Kuchnia" area >= 30m2
}
```
