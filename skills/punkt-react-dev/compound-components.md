# Compound Components

Parents share state with their children through React context. Model: `src/components/accordion/Accordion.tsx`, which creates `AccordionContext` and exports `useAccordionContext()`. `AccordionItem.tsx` reads it and lets its own props win (`name || contextName`). A module that calls `createContext` needs `'use client'` ([component-implementation-rules.md](component-implementation-rules.md#use-client-and-server-components)).

## Option groups

The behaviour shared with Elements is in [cross-framework.md](../punkt-elements-dev/cross-framework.md#option-groups). React specifics:

- `RadioGroupContext` (`radiogroup/RadioGroupContext.ts`) and `CheckboxGroupContext` (`checkboxgroup/CheckboxGroupContext.ts`) default to `null`. Without a provider, `PktRadioButton` and `PktCheckbox` render exactly as they do alone.
- Props on the option win: `name ?? group?.name`, and `defaultChecked ?? group.defaultValue …`. `hasTile`, `hasError` and `disabled` are OR-ed with the group.
- A controlled group (`value` set) overrides `checked` on the options, and warns in the console when an option sets `checked` as well.
- `useOptionGroupField` (`src/hooks/useOptionGroupField.ts`) gives the root element behind `ref` a `name`, a readable and writable `value`, and a `focus()` that focuses the checked or first option. The `value` is computed from the DOM: checked inputs that aren't `:disabled`, in DOM order, like `FormData`. This is what makes React Hook Form's `register` work on the group.
- The option calls its own `onChange`, `onFocus` and `onBlur` first, then the group's. The group calls its `onChange` with an event whose `target` and `currentTarget` are the root element, so `event.target.value` is the group value. That is what `Controller`'s `field.onChange` and Formik read.
- `PktCheckboxGroup` with `required` calls `setCustomValidity()` on every checkbox while none is checked: after every render, on change and after a form reset.
- `radiogroup/RadioGroup.forms.test.tsx` and `checkboxgroup/CheckboxGroup.forms.test.tsx` run React Hook Form in every pattern. `src/utils/option-contexts.tsx` runs the same option test alone and in a group.
