# File service
Support open file picker to pick files, open camera to capture photos and videos

## Interface
    public interface IFileService

    {
        Task<FileResult?> OpenCameraAsync();
        Task<FileResult?> OpenFilePickerAsync();
    }
## Usage
### Construction Injection
        private readonly IFileService _fileService;

        public YourViewModel(IFileService fileService)
        {
            _fileService = fileService;
        }
### Example Usage
`await _fileService.OpenFilePickerAsync();`


`await _fileService.OpenCameraAsync();`