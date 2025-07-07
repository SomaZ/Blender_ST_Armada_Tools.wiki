This page is based on Steve Williams "Storm3D Object Definition (SOD) File Format" document you can find [here](http://armadafiles.com/files/armada-2/official-releases/other/storm3d-object-definition-sod-file-format-18/details). The only format version that was described was 1.8. All other versions were reverse engineered with a hex editor and observations made with files exported with this addon. SOD versions 1.0 and 1.2 aren't documented here.

Basic structure:
| Type | SOD Version | Note |
| - | - | - |
| 1. Header | ALL | - |
| 2. Hierarchy | <= 1.6 | Undocumented |
| 3. Materials | ALL | - |
| 4. Nodes | ALL | - |
| 5. Animation Channels | ALL | - |
| 6. Animation References | >= 1.6 | - |

## Header
| Name | Type | Values |
| - | - | - |
| Identifier | 10 x BYTE | "StarTrekDB" in versions <= 1.5, "Storm3D_SW" in versions >= 1.6 |
| Version | FLOAT | 1.0 - 1.93 |

## Hierarchy
| Name | Type |
| - | - |
| Count | UINT16 |
| Entries[Count] | Relation |

### Relation
| Name | Type |
| - | - |
| first | IDENTIFIER |
| second | IDENTIFIER |
| unknown | 7 x BYTE |

## Materials
| Name | Type |
| - | - |
| Count | UINT16 |
| Materials[Count] | Material |

### Material
| Name | Type | Values | Note |
| - | - | - | - |
| Name | IDENTIFIER  | | |
| Ambient color | 3 x FLOAT | RGB | only used when lighting model is 1 or 2 |
| Diffuse color | 3 x FLOAT | RGB | |
| Specular color | 3 x FLOAT | RGB | only used when lighting model is 2 |
| Specular power | FLOAT | Scalar | Phong lighting exponent |
| Lighting model | BYTE | 1,2,3 | Constant, Lambert, Phong lighting |
| unknown | BYTE | | only in SOD versions >= 1.9 |

## Nodes
| Name | Type |
| - | - |
| Count | UINT16 |
| Nodes[Count] | Node |

### Node
| Name | Type | Note |
| - | - | - |
| Type | UINT16 | |
| Name | IDENTIFIER | |
| Parent | IDENTIFIER | |
| Translation | MAT34 | |
| Data | Emitter or Mesh | only if type is 12 (emitter) or 1 (mesh) |

### Emitter
| Name | Type |
| - | - |
| Emitter | IDENTIFIER |

### Mesh
| Name | Type | Note |
| - | - | - |
| Material type | IDENTIFIER | only in SOD versions >= 1.7 |
| Mesh flags | UINT32 | only in SOD versions >= 1.93 |
| Number of textures | UINT32 | only in SOD versions >= 1.93 |
| Texture | IDENTIFIER | |
| unknown flag | UINT32 | only in SOD versions >= 1.93 |
| Bumpmap | IDENTIFIER | only in SOD versions >= 1.93 and number of textures is 2 |
| Bumptype | UINT32 | only in SOD versions >= 1.93 and number of textures is 2 |
| Borg texture | IDENTIFIER | only in SOD versions >= 1.92 |
| unknown flag | UINT16 | only in SOD versions >= 1.91 |
| Number of vertices | UINT16 | |
| Number of texture coordinates | UINT16 | |
| Number of material groups | UINT16 | |
| Vertex positions[Number of vertices] | 3 x FLOAT | |
| Vertex texture coordinates[Number of texture coordinates] | 2 x FLOAT | |
| Material groups[Number of material groups] | Group | |
| Cull type | BYTE | |
| unknown count | UINT16 | |
| unknown info[unknown count] | UINT16 | |

### Group
| Name | Type | Note |
| - | - | - |
| Face count | UINT16 | |
| Material | IDENTIFIER | References a sod material |
| Faces[Face count] | Face | |

### Face
| Name | Type |
| - | - |
| Index first position | UINT16 |
| Index first texture coordinate | UINT16 |
| Index second position | UINT16 |
| Index second texture coordinate | UINT16 |
| Index third position | UINT16 |
| Index third texture coordinate | UINT16 |

## Animation Channels
| Name | Type |
| - | - |
| Count | UINT16 |
| Channels[Count] | Channel |

### Channel
| Name | Type | Note |
| - | - | - |
| Name | IDENTIFIER | |
| Keyframe count | UINT16 | |
| Animation length | FLOAT | |
| Animation type | UINT16 | |
| Data[Keyframe count] | MAT34 or FLOAT | default MAT34, if animation type is 5 then it's FLOATS, Type 5 is Armada II only |

## Animation References
| Name | Type |
| - | - |
| Count | UINT16 |
| References[Count] | Reference |

### Reference
| Name | Type | Note |
| - | - | - |
| Type | BYTE | Always 4 |
| Node to animate | IDENTIFIER | |
| Animation name | IDENTIFIER | |
| Animation offset | FLOAT | only in SOD versions >= 1.8 |