# Stepper

Shows progress through a multi-step process: which step the user is on, which are done and which are ahead. For wizards and multi-step forms; see [multi-step-forms.md](../punkt-form-design/multi-step-forms.md) for how to build the flow.

**React:** `PktStepper` + `PktStep` · **Elements:** none (React only) · **Dark mode:** yes

## Props

### PktStepper

| Prop (React)                | Type                           | Default      | Description                                    |
| --------------------------- | ------------------------------ | ------------ | ---------------------------------------------- |
| `activeStep`                | number                         | **required** | Index of the active step, from 0               |
| `orientation`               | `"vertical"` \| `"horizontal"` | `"vertical"` | `horizontal` for wide layouts                  |
| `hideNonActiveStepsContent` | boolean                        | `true`       | Hides the content of the other steps           |
| `hideNonActiveSteps`        | boolean                        | `false`      | Hides the title and content of the other steps |

### PktStep

| Prop (React) | Type                                           | Default        | Description                                                                    |
| ------------ | ---------------------------------------------- | -------------- | ------------------------------------------------------------------------------ |
| `title`      | string                                         | **required**   | Step title                                                                     |
| `status`     | `"completed"` \| `"current"` \| `"incomplete"` | `"incomplete"` | Status shown by the step's icon. The `current` step gets `aria-current="step"` |

Children of `PktStep` are the step's content, shown while it is active.

## Example

```jsx
import { PktStep, PktStepper } from '@oslokommune/punkt-react'

<PktStepper activeStep={1}>
  <PktStep title="Om deg" status="completed" />
  <PktStep title="Adresse" status="current">
    <AddressForm />
  </PktStep>
  <PktStep title="Oppsummering" status="incomplete" />
</PktStepper>
```
