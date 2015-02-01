# Ikagaka 1.0 API Specifications

Webブラウザで動く伺か互換環境"如何か"はIkagaka1.0仕様に基づいたコンポーネントを組み合わせて開発されています。

このコンポーネントを再利用することで、例えば"如何か"と同じ描画エンジンを利用したシェルエディタや、ベースウェアと連帯した栞エディタなどの開発が容易になります。

また、このコンポーネント仕様と互換のコンポーネントに切り替えることで、従来のシェル描画エンジンからMMDやSVGを利用したシェル描画エンジンの利用も想定しています。

# Ikagaka Compornents

* NamedManager API
  * Shell API
  * Balloon API
* NanikaManager API
  * Nanika API
    * Ghost API
    * SakuraScript API
* FileSystem

## Ikagaka NamedManager API
see also: https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Named-API

### Ikagaka Shell API
see also: https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Named-API

### Ikagaka Balloon API
see also: https://github.com/Ikagaka/Named.js/wiki/Ikagaka-Named-API

## Ikagaka Ghost API
see also: https://github.com/Ikagaka/Ghost.js/wiki/Ikagaka-Ghost-API

## Ikagaka Storage API
see also: https://github.com/Ikagaka/NanikaStorage
see also: https://github.com/Ikagaka/NarLoader

```typescript
interface NanikaStorageIF {
  ghost( dirpath: string ): Promise<NanikaDirectoryIF>;
  ghost( dirpath: string, directory: NanikaDirectoryIF, merge: boolean ): Promise<NanikaDirectoryIF>;
  ghost_master( dirpath: string ): Promise<NanikaDirectoryIF>;
  ghost_master( dirpath: string, directory: NanikaDirectoryIF, merge: boolean ): Promise<NanikaDirectoryIF>;
  balloon( dirpath: string): Promise<NanikaDirectoryIF>;
  balloon( dirpath: string, directory: NanikaDirectoryIF, merge: boolean ): Promise<NanikaDirectoryIF>;
  shell( dirpath: string, shellpath: string ): Promise<NanikaDirectoryIF>;
  shell( dirpath: string, shellpath: string, directory: NanikaDirectoryIF, merge: boolean ): Promise<NanikaDirectoryIF>;
  base_profile(): Promise<BaseProfileIF>;
  base_profile( profile: BaseProfileObject ): Promise<BaseProfileIF>;
  ghost_profile( dirpath: string): Promise<GhostProfileIF>;
  ghost_profile( dirpath: string, profile: GhostProfileIF ): Promise<GhostProfileIF>;
  balloon_profile( dirpath: string): Promise<BalloonProfileIF>;
  balloon_profile( dirpath: string, profile: BalloonProfileIF ): Promise<BalloonProfileIF>;
  shell_profile( dirpath: string ): Promise<ShellProfileIF>;
  shell_profile( dirpath: string, profile: ShellProfileIF ): Promise<ShellProfileIF>;
}

interface BaseProfileIF {}
interface GhostProfileIF {}
interface BalloonProfileIF {}
interface ShellProfileIF {}

interface NanikaDirectoryIF {
  files: { [filepath]: NanikaFileIF|NanikaDirectoryIF; };
  asArrayBuffer(): { [filepath]: ArrayBuffer; };
  listChildren(): string[];
  addDirectory( dir: { [filepath]: ArrayBuffer; } ): NanikaDirectoryIF;
  getDirectory( dirpath: string ): NanikaDirectoryIF;
  wrapDirectory( dirpath: string ): NanikaDirectoryIF;
  getElements( elempaths: string[] ): NanikaDirectoryIF;
  removeElements( elempaths: string[] ): NanikaDirectoryIF;
  hasElement( elempath: string ): boolean;
}

interface NanikaFileIF {
  buffer(): Promise<ArrayBuffer>;
  toString(): Promise<string>;
}
```