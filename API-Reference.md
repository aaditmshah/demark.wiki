This is the API reference of the [`@demark/parser`](https://www.npmjs.com/package/@demark/parser) package.

# Parser API

<details>
<summary><strong>Type <code>Stream&lt;A&gt;</code></strong></summary>

<br/>`Stream<A>` represents a non-empty array with elements of type `A`.

**Type Declaration**

```typescript
type Stream<A> = [A, ...A[]];
```
</details>

<details>
<summary><strong>Type <code>Data</code></strong></summary>

<br/>`Data` represents some textual content or a nested tag group of a tag.

**Type Declaration**

```typescript
type Data = string | TaggedContentGroup;
```
</details>

<details>
<summary><strong>Type <code>Content</code></strong></summary>

<br/>`Content` represents the content of a tag, i.e. everything between the curly brackets of some tagged content.

**Type Declaration**

```typescript
type Content = Stream<Data>;
```
</details>

<details>
<summary><strong>Interface <code>TaggedContent</code></strong></summary>

<br/>`TaggedContent` represents tags such as `\link{anchor text}` or `~href{https://en.wikipedia.org/wiki/Anchor_text}`.

**Type Declaration**

```typescript
interface TaggedContent {
  tag: string;
  content: Content;
}
```
</details>

<details>
<summary><strong>Type <code>TaggedContentGroup</code></strong></summary>

<br/>`TaggedContentGroup` represents tag groups such as `\link{anchor text}~href{https://en.wikipedia.org/wiki/Anchor_text}`.

**Type Declaration**

```typescript
type TaggedContentGroup = Stream<TaggedContent>;
```
</details>

<details>
<summary><strong>Function <code>parse</code></strong></summary>

<br/>The `parse` function parses a Demark file into an AST.

**Type Declaration**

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
<summary><strong>Interface <code>State&lt;T&gt;</code></strong></summary>

<br/>`State<T>` represents the internal state of a decoder.

**Type Declaration**

```typescript
interface State<T> {
  array: T[];
  index: number;
}
```
</details>

<details>
<summary><strong>Interface <code>Result&lt;T, A&gt;</code></strong></summary>

<br/>`Result<T, A>` represents the return value of a decoder.

**Type Declaration**

```typescript
interface Result<T, A> {
  state: State<T>;
  value: A;
}
```
</details>

<details>
<summary><strong>Type <code>Decoder&lt;T, A&gt;</code></strong></summary>

<br/>`Decoder<T, A>` represents a decoder which tries to decode arrays of type `T[]` into a value of type `A`.

**Type Declaration**

```typescript
type Decoder<T, A> = (state: State<T>) => Result<T, A>;
```
</details>

<details>
<summary><strong>Type <code>Decoders&lt;T, A&gt;</code></strong></summary>

<br/>`Decoders<T, A>` represents an array of decoders. For example, `Decoders<T, [A, B, C]>` is equivalent to `[Decoder<T, A>, Decoder<T, B>, Decoder<T, C>]`.

**Type Declaration**

```typescript
type Decoders<T, A> = {
  [K in keyof A]: Decoder<T, A[K]>;
};
```
</details>

<details>
<summary><strong>Function <code>pure</code></strong></summary>

<br/>The `pure` function returns a pure decoder. A pure decoder always succeeds with the given input value. It also doesn't modify the internal state.

**Type Declaration**

```typescript
const pure: <A>(value: A) => <T>(state: State<T>) => Result<T, A>;
```
</details>
