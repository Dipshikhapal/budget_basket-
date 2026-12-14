#include <iostream>
#include <vector>
#include <string>
#include <algorithm>
using namespace std;

int main() {
    int n, budget;

    cout << "Enter total items: ";
    cin >> n;

    vector<string> name(n);
    vector<int> price(n), priority(n);

    cout << "\nEnter Item Names :" << endl;
    for (int i = 0; i < n; i++) {
        cout << "Item " << i + 1 << " Name: ";
        cin >> name[i];
    }

    cout << "\nEnter Item Prices :" << endl;
    for (int i = 0; i < n; i++) {
        cout << name[i] << " Price: ";
        cin >> price[i];
    }

    cout << "\nEnter Item Priorities :" << endl;
    for (int i = 0; i < n; i++) {
        cout << name[i] << " Priority: ";
        cin >> priority[i];
    }

    cout << "\nEnter Budget: ";
    cin >> budget;

    vector<vector<int>> dp(n + 1, vector<int>(budget + 1, 0));

    for (int i = 1; i <= n; i++) {
        for (int b = 1; b <= budget; b++) {
            if (price[i - 1] <= b) {
                int take = priority[i - 1] + dp[i - 1][b - price[i - 1]];
                int skip = dp[i - 1][b];
                dp[i][b] = max(take, skip);
            } else {
                dp[i][b] = dp[i - 1][b];
            }
        }
    }

    int maxP = dp[n][budget];
    int b = budget;

    if (maxP == 0) {
        cout << "\nOut of Budget! No items can be bought." << endl;
    } else {
        cout << "\nMax Priority: " << maxP << endl;
        cout << "Buy Items:\n";

        for (int i = n; i > 0 && maxP > 0; i--) {
            if (maxP != dp[i - 1][b]) {
                cout << "- " << name[i - 1] << " (" << price[i - 1] << " Tk)\n";
                maxP -= priority[i - 1];
                b -= price[i - 1];
            }
        }
    }

    return 0;
}
