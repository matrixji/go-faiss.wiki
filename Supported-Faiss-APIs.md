go-faiss using cgo with faiss's c_api, below is supported header list:

based on [faiss:699a9712](https://github.com/facebookresearch/faiss/commit/699a9712b9575a90dc36728324e483557310301e)

- [ ] AutoTune_c.h
- [x] clone_index_c.h
- [ ] Clustering_c.h
- [x] error_c.h
- [x] error_impl.h (no exported functions)
- [x] faiss_c.h (no exported functions)
- [ ] IndexBinary_c.h
- [x] Index_c.h
- [x] index_factory_c.h
- [ ] IndexFlat_c.h
- [ ] index_io_c.h
- [ ] IndexIVF_c.h
- [ ] IndexIVFFlat_c.h
- [ ] IndexLSH_c.h
- [ ] IndexPreTransform_c.h
- [ ] IndexReplicas_c.h
- [ ] IndexScalarQuantizer_c.h
- [ ] IndexShards_c.h
- [ ] macros_impl.h
- [ ] MetaIndexes_c.h
- [ ] utils/distances_c.h
- [ ] VectorTransform_c.h
- [ ] gpu/DeviceUtils_c.h
- [ ] gpu/GpuAutoTune_c.h
- [ ] gpu/GpuClonerOptions_c.h
- [ ] gpu/GpuIndex_c.h
- [ ] gpu/GpuIndicesOptions_c.h
- [ ] gpu/GpuResources_c.h
- [ ] gpu/macros_impl.h
- [ ] gpu/StandardGpuResources_c.h
- [ ] impl/AuxIndexStructures_c.h