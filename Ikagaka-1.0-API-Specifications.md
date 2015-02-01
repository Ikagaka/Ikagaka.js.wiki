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
  ghost( dirpath: string, directory: NanikaDirectoryIF, merge?: boolean ): Promise<NanikaDirectoryIF>;
  // storage.ghost('akos').then(function(dir){...});
  // storage.ghost('akos', dir).then(function(dir){...});
  // dirpathで指定されたゴーストディレクトリbaseware/ghost/dirpath/を読み出し、書き込みします。
  // 引数directoryはNanikaDirectoryです。
  // 引数directoryが指定されれば内容をファイルシステムに書き込みます。 mergeがtrueなら上書き、そうでないなら以前の内容を削除してから書き込みます。
  // 返り値はファイルシステムから読み出したNanikaDirectoryを解決値とするPromiseです。

  ghost_master( dirpath: string ): Promise<NanikaDirectoryIF>;
  ghost_master( dirpath: string, directory: NanikaDirectoryIF, merge?: boolean ): Promise<NanikaDirectoryIF>;
  // storage.ghost_master('akos').then(function(dir){...});
  // storage.ghost_master('akos', dir).then(function(dir){...});

  balloon( dirpath: string): Promise<NanikaDirectoryIF>;
  balloon( dirpath: string, directory: NanikaDirectoryIF, merge?: boolean ): Promise<NanikaDirectoryIF>;
  // storage.balloon('origin').then(function(dir){...});
  // storage.balloon('origin', dir).then(function(dir){...});

  shell( dirpath: string, shellpath: string ): Promise<NanikaDirectoryIF>;
  shell( dirpath: string, shellpath: string, directory: NanikaDirectoryIF, merge?: boolean ): Promise<NanikaDirectoryIF>;
  // storage.shell('akos', 'master').then(function(dir){...});
  // storage.shell('akos', 'master', dir).then(function(dir){...});

  base_profile(): Promise<BaseProfileIF>;
  base_profile( profile: BaseProfileIF ): Promise<BaseProfileIF>;
  ghost_profile( dirpath: string): Promise<GhostProfileIF>;
  ghost_profile( dirpath: string, profile: GhostProfileIF ): Promise<GhostProfileIF>;
  balloon_profile( dirpath: string): Promise<BalloonProfileIF>;
  balloon_profile( dirpath: string, profile: BalloonProfileIF ): Promise<BalloonProfileIF>;
  shell_profile( dirpath: string ): Promise<ShellProfileIF>;
  shell_profile( dirpath: string, profile: ShellProfileIF ): Promise<ShellProfileIF>;
  // プロファイルを読み出し、書き込みします。
}

interface BaseProfileIF {}
interface GhostProfileIF {}
interface BalloonProfileIF {}
interface ShellProfileIF {}
// プロファイルのJSONのスキーマです。

interface NanikaDirectoryIF {
  files(): Promise<{ [filepath]: NanikaFileIF|NanikaDirectoryIF; }>;
  asArrayBuffer(): Promise<{ [filepath]: ArrayBuffer; }>;
  listChildren(): Promise<string[]>;
  addDirectory( dir: { [filepath]: ArrayBuffer; } ): NanikaDirectoryIF;
  getDirectory( dirpath: string ): NanikaDirectoryIF;
  wrapDirectory( dirpath: string ): NanikaDirectoryIF;
  getElements( elempaths: string[] ): NanikaDirectoryIF;
  removeElements( elempaths: string[] ): NanikaDirectoryIF;
  hasElement( elempath: string ): Promise<boolean>;
}

interface NanikaFileIF {
  read(): Promise<ArrayBuffer>;
  toString(): Promise<string>;
}
```