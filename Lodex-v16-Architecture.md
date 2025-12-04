# Software Architecture

## Packages

Lodex v16 has been split into multiple packages in order to allow 

### Common Packages

### Applications

## Environments

### Development Environment

Lodex V16 has been migrated to TypeScript for type safety and bertter detection of erreors during build.

### Production Environment

## Lodex Configuration

### Enrichers

The enricher catalog is available in the same file as Lodex v15: `src/app/custom/enrichers/enrichers-catalog.json`

### Precomputers

The precompute catalog is available in the same file as Lodex v15: `src/app/custom/precomputers/precomputers-catalog.json`

### Themes

Lodex themes are stored in the same directory as Lodex v15: `src/app/custom/themes`.

## Custom Configuration

Lodex v16 still supports custom configuration paths from Lodex v15
- `/app/src/app/custom/exporters/`
- `/app/src/app/custom/routines/`
- `/app/src/app/custom/loaders/`