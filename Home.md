### MacOS Homebrew & Automatic1111 install Via Jamf Pro Policy ### 
#!/bin/bash

# Step 1: Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Check if Homebrew is installed successfully
if [[ $? -ne 0 ]]; then
    echo "Homebrew installation failed."
    exit 1
fi

# Step 2: Install required packages
brew install cmake protobuf rust python@3.10 git wget

# Check if package installation is successful
if [[ $? -ne 0 ]]; then
    echo "Package installation failed."
    exit 1
fi

# Step 3: Clone the AUTOMATIC1111 repository
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui

# Check if the repository is cloned successfully
if [[ $? -ne 0 ]]; then
    echo "Repository cloning failed."
    exit 1
fi

echo "All steps completed successfully."
exit 0
