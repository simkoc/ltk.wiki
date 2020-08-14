### pack

```
pack widget &key anchor ipady ipadx pady padx before after expand (fille :none) (side :top)
     widget - the widget to pack (into the master given at construction)
     anchor -
     ipady -
     ipadx -
     pady  -
     padx  -
     before -
     after -
     expand - whether to expand to completely fill up any remaining space in the parent (though does not the expand the widget itself)
     fill - whether to fill remaining available space in the given axis of the parent {:none,:x,:y,:both}
     side - where to pack to, similar to div float command. {:top,:left,:right,:bottom}
```  