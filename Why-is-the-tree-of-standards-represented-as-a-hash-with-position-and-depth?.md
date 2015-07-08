This choice comes from my experience building Common Curriculum. Common Curriculum is a collaborative, real time planner with lots of drag and drop. In building it, we've had to throw out perfectly fine ways of describing hierarchy that add complexity to the front end sortable code or don't commute well when merging in changes from collaborators.

The advantage to storing the position as integers (that increase by 1000 between elements in the set) allows a reorder to update one and only one standard (except in the case where the positions need to be rebalanced). This makes the most atomic change possible which means it won't clobber another's collaborator's change.

There's a similar logic to storing the depth field as an integer. However, the other big advantage to storing the depth field as an integer is the client side code becomes vastly simpler when indenting/outdenting is the changing of a property instead of the reordering of a tree.

While the position & the depth are fantastic for editing documents, they don't work as well in all cases for rendering the list. The position/depth fields can be used to generate a tree. E.g.:

```ruby
    # Reversed because (for whatever reason), I find it easier to think about
    # this algorithm if I move from up (instead of down) a tree
    standards = standardSet["standards"].values.sort_by{|s| s["position"]}.reverse
    
    standards.each_with_index.map{|standard, i|
      last_standard = standard
      ancestors = standards[i+1..-1].inject([]){ |acc, ss|
        
        # If it's a root standard, we're done here and can break
        if ss["depth"] == 0
          acc.push(ss)
          break acc
          
        # If the standard is a level above the last standard we pushed onto the ancestor array,
        # we add it to the ancestors array and set it to be the new last_standard
        elsif ss["depth"] < last_standard["depth"]
          last_standard = ss
          next acc.push(ss)

        # Otherwise, we'll just call next
        else
          next acc
        end
      }
```

This field will be a read-only field in the API, but the canonical source for the tree will be depth & position.