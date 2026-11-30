# Example for RISC OS

An example replacement icon-border provider for the RISC OS Wimp.

```mermaid
flowchart LR
    client["Wimp icon redraw"] -->|calls| component["Example icon border"]
    component -->|plots| output["Example button outline"]
```

## Integration

The veneer connects the example to the Wimp border interface. The border and
test files illustrate how a provider interprets an icon's state and plots an
outline.

See the [IconBorders overview](https://gitlab.gerph.org/riscos/riscos/-/tree/master/Sources/Desktop/IconBorders) for the wider component relationships.

## Documentation and source

- [docs/!ReadMe](docs/%21ReadMe)
- [c/veneer](c/veneer)
- [c/testborders](c/testborders)
