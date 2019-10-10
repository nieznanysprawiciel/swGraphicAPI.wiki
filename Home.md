swGraphicAPI is set of libraries providing common interface for rendering and assets managment.


## Plans

### Rendering

- [ ] Rendering through commands queue

### Graphic APIs

- [ ] OpenGL implementation
- [ ] DirectX 12 implementation
- [ ] Vulcan implementation

### Assets

- [ ] FBX Loader
    - [ ] Create library in new repository
    - [ ] Rewrite functionalities from SWEngine
    - [ ] Add project that creates dynamic library (developer will choose if he links static or dynamic lib)
- [ ] MaterialAsset
    - [ ] Utilities for ParametricBuffers
    - [ ] swMaterial file format
        - [ ] Enable saving relative texture paths (except path aliases)
        - [ ] Save and load material shading model parameters without need of WrapperType

### ResourceManager

    - [ ] In Loader implementation realtive path is resolved realtive to loaded file path (not working directory)
