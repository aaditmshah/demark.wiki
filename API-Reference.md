This is the API reference of the [`@demark/parser`](https://www.npmjs.com/package/@demark/parser) package.

# Parser API

<details>
<summary>

## Type `Stream<A>`
</summary>

`Stream<A>` represents a non-empty array with elements of type `A`.

### Type Declaration

```typescript
type Stream<A> = [A, ...A[]];
```
</details>

<details>
<summary>

## Type `Data`
</summary>

`Data` represents some textual content or a nested tag group of a tag.

### Type Declaration

```typescript
type Data = string | TaggedContentGroup;
```
</details>

<details>
<summary>

## Type `Content`
</summary>

`Content` represents the content of a tag, i.e. everything between the curly brackets of some tagged content.

### Type Declaration

```typescript
type Content = Stream<Data>;
```
</details>

<details>
<summary>

## Interface `TaggedContent`
</summary>

`TaggedContent` represents tags such as `\link{anchor text}` or `~href{https://en.wikipedia.org/wiki/Anchor_text}`.

### Type Declaration

```typescript
interface TaggedContent {
  tag: string;
  content: Content;
}
```
</details>

<details>
<summary>

## Type `TaggedContentGroup`
</summary>

`TaggedContentGroup` represents tag groups such as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.

### Type Declaration

```typescript
type TaggedContentGroup = Stream<TaggedContent>;
```
</details>

<details>
<summary>

## Function `parse`
</summary>

The `parse` function parses a Demark file into an AST.

### Type Declaration

```typescript
const parse: (bytes: Uint8Array) => TaggedContentGroup;
```

### Usage

```typescript
import { readFile } from "node:fs/promises";
import { inspect } from "node:util";
import * as dm from "@demark/parser";

const main = async () => {
  const bytes = await readFile("./path/to/example.dm");
  const result = dm.parse(bytes);
  console.log(inspect(result, false, null, true));
};

main().catch((error) => {
  console.error(inspect(error, false, null, true));
});
```
</details>

# Decoder API

<details>
<summary>

## Interface `State<T>`
</summary>

`State<T>` represents the internal state of a decoder.

### Type Declaration

```typescript
interface State<T> {
  array: T[];
  index: number;
}
```
</details>

<details>
<summary>

## Interface `Result<T, A>`
</summary>

`Result<T, A>` represents the return value of a decoder.

### Type Declaration

```typescript
interface Result<T, A> {
  state: State<T>;
  value: A;
}
```
</details>

<details>
<summary>

## Type `Decoder<T, A>`
</summary>

`Decoder<T, A>` represents a decoder which tries to decode arrays of type `T[]` into a value of type `A`.

### Type Declaration

```typescript
type Decoder<T, A> = (state: State<T>) => Result<T, A>;
```
</details>

<details>
<summary>

## Type `Decoders<T, A>`
</summary>

`Decoders<T, A>` represents an array of decoders. For example, `Decoders<T, [A, B, C]>` is equivalent to `[Decoder<T, A>, Decoder<T, B>, Decoder<T, C>]`.

### Type Declaration

```typescript
type Decoders<T, A> = {
  [K in keyof A]: Decoder<T, A[K]>;
};
```
</details>

<details>
<summary>

## Function `pure`
</summary>

The `pure` function returns a pure decoder. A pure decoder always succeeds with the given input value. It also doesn't modify the internal state.

### Type Declaration

```typescript
const pure: <A>(value: A) => <T>(state: State<T>) => Result<T, A>;
```
</details>
